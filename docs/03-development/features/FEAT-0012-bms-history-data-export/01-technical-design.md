# FEAT-0012 BMS 历史数据查询与异步导出通知 - 技术设计

- status: review
- owner: payhon
- last_updated: 2026-12-24
- related_feature: FEAT-0012
- version: v0.1.0

## 1. 总体方案
- 后端提供按设备历史查询。`long` 读取 `telemetry_datas` 与 `attribute_history_datas`，`wide` 只读取共同遥测。
- 查询接口支持 `view_mode=long|wide`：
  - `long`：按“时间 + 数据类型 + 标识符 + 值”返回行。
  - `wide` 按“时间行 + 核心遥测列”返回行与列定义，列定义与宽表 Excel 共用。
- 导出采用异步任务表 `bms_history_export_jobs`，后台 goroutine 生成 Excel 文件。
- 导出成功后通过用户维度 WebSocket 通道推送消息，前端消息中心展示“已完成未下载”任务。

## 2. 后端设计
### 2.1 数据表
1. `attribute_history_datas`
   - 作用：属性历史明细（append-only）。
   - 索引：`(tenant_id, device_id, ts DESC)`、`(tenant_id, device_id, key, ts DESC)`。
2. `bms_history_export_jobs`
   - 字段：任务状态、查询条件快照（device/view_mode/time）、文件信息、过期时间、下载时间。
   - 索引：`(tenant_id, creator_user_id, status, downloaded_at)`、`(tenant_id, created_at DESC)`。

### 2.2 属性入库链路
- 在 `internal/storage/direct_writer.go` 中：
  - 保留 `attribute_datas` 最新值 upsert。
  - 同步追加一条 `attribute_history_datas` 记录。

### 2.3 接口
挂载前缀：`/api/v1/battery`
1. `GET /history/devices`：设备筛选列表（分页/关键字）。
2. `GET /history`：历史查询（`device_id/view_mode/start_time/end_time/page/page_size`）。
3. `POST /history/export`：创建异步导出任务。
4. `GET /history/export/jobs/pending`：已完成未下载任务列表。
5. `GET /history/export/download?task_id=...`：固定下载路由。
6. `GET /history/export/ws`：导出通知 WebSocket。

### 2.4 WebSocket
- 新增用户维度 WS 管理器（Redis PubSub + 本地连接池）。
- 推送事件：`bms_history_export_complete`，包含 `task_id/file_name/download_url/finished_at`。
- 通知范围：仅任务创建人 `creator_user_id`。

### 2.5 安全与隔离
- 统一基于 `claims.tenant_id` + 组织子树过滤设备范围。
- 下载任务需校验任务归属（租户/创建人）。
- 前后端分别校验查询和导出跨度。查询最长一年，导出最多 31 天，均包含上限。详见 [FEAT-0081](../FEAT-0081-warranty-and-history/01-technical-design.md)。

### 2.6 宽表字段与分行

- 以蓝牙上报核心字段为基准，在后端定义有序的双语指标及 4G 遥测别名。比较别名仅限同一设备、同一采样，标准字段优先。设备属性、JSON 快照和内部状态留在长表。
- [FEAT-0083](../FEAT-0083-bms-history-capacity/01-technical-design.md) 在 SOC 后增加设计、剩余和满充容量（mAh）。每个采样时刻依次使用有效的标准字段、`energy.*` 别名、同租户同设备同毫秒的 `bms.snapshot`。快照只补足已有行，长表只列出实际存储的数据点。宽表 Excel 使用数值单元格。
- 宽表在线查询和导出共用核心遥测筛选。先过滤无有效指标值的记录，再按毫秒归集各时间点的指标值，各指标的标准字段优先于别名。
- 4G Bridge 独立写入 `0x0100`、`0x0141` 帧。对于通讯类型为 4G 的设备（`bms_comm_type = 2`），宽表按时间倒序处理，取每组最新时间戳作为行时间，向前合并最多 5000 毫秒的记录。同一指标取最新有效值。超过当前行时间 5000 毫秒的第一条记录开启下一行。蓝牙、双模及未标记通讯类型的设备按毫秒成行。
- 4G 在线宽表先迭代查询范围内的有效时间戳，计算合并行总数及当前页的时间范围，再取当前页的指标值。两个查询使用同一只读快照。Excel 按相同的分组规则逐行写入。
- Pack 单体总电压按一位小数转换为宽表展示值。Excel 以数字单元格和 `0.0` 格式输出。

## 3. 前端设计
1. 新增页面：`/bms/battery/history`（`view.bms_battery_history`）。
2. 页面布局：左筛选（设备列表 + 搜索 + 可折叠）/右查询区（日期、视图切换、导出、表格、分页）。
3. 长宽表：
   - 长表固定列。
   - 宽表根据后端 `columns` 渲染，使用统一双语 `display_name` 和后端已格式化的电压值。
4. 全局消息中心：
   - 顶部右上角新增消息图标（位于语言切换前）。
   - 未读闪烁，点击 Popover 展示“已完成未下载”任务表。
   - 点击下载后调用固定下载接口并移除任务行。
5. WS 连接：token query 方式连接导出通知通道，断线自动重连，进入页面/登录后可恢复任务列表。

### 3.1 双语标题规则
- 固定列统一为：`时间 / Time`、`数据类型 / Data Type`、`标识符 / Identifier`、`数据名称 / Data Name`、`值 / Value`。
- 数据类型统一为：`遥测 / Telemetry`、`属性 / Attribute`。
- 宽表字段采用固定的中英文映射，同时返回标准 identifier。
- Excel 长表使用固定双语标题，Excel 宽表复用在线宽表标题。

## 4. 兼容与发布
- 数据层新增历史表不影响现有属性读取逻辑。
- 导出任务为增量功能，不影响电池列表已有导出。
- 需要执行 SQL 补丁并发布前后端同版本。
