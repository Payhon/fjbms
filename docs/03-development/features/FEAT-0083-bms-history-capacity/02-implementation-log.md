# FEAT-0083 实施记录

- status: review
- owner: payhon
- last_updated: 2026-12-24
- related_feature: FEAT-0083
- version: v0.1.0

## 2026-12-24

### 协议和采集

两份同名反馈文档内容一致，本次范围为用户明确提出的三项容量。核对协议和 `common/lib/bms-protocol/status-parser.ts` 后确认原有状态读取已解析全部三项。旧端只在低频快照中携带这些读数，两个快照之间有 SOC 却缺少可单独查询的容量数据。

在 `fjbms-uniapp/pages/device-battery/useBatteryDetail.ts` 中将本次蓝牙读取的有效容量加入核心包。保持原定时、队列和快照策略，旧服务明确拒收新增字段时兼容重试。用模拟寄存器验证两个连续采样，测试支持输出两次上报的 JSON 供后端复测。

### 云端保存和查询

- `backend/internal/service/app_battery.go` 校验并写入三项数值，沿用当前值、历史遥测和原有时间戳。旧端单次请求缺字段时从同一包的快照中补足。
- `backend/internal/service/battery_history.go` 补充双语指标和 4G 别名，保留现有毫秒采样及 4G 分组。已有历史宽表行可关联同设备、同租户、同一毫秒的旧快照。长表保留原始记录。Excel 使用相同的容量字段与单位。
- 未新增数据库表、迁移脚本或配置。未执行批量回填。

### 后台展示

`frontend/src/views/bms/battery/history/` 使用服务端列顺序，调整双语表头换行和横向滚动。长表和宽表都保留数值 0，缺失值显示短横线。保留查询一年、导出 31 天的限制。

### 核验

使用模拟微信小程序请求、Gin 接口、独立 PostgreSQL 和本地浏览器核对采集至显示的数据。详见[测试报告](03-test-report.md)与[发布说明](04-release-note.md)。

### 生产发布与版本递增

2026-12-24 按授权执行 `prod-0083-20261224_155845`。先核对上次线上版本并备份，再更新 Go 服务，通过健康检查后切换 Web 入口。运行配置、旧静态资源及域名验证文件保留。确认公网登录页和历史页面资源正常后，将 `fjbms-uniapp/manifest.json` 从 1.2.7（127）递增至 1.2.8（128）。未进行客户端打包、上传或发布。
