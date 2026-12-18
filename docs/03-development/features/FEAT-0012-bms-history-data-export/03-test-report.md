# FEAT-0012 BMS 历史数据查询与异步导出通知 - 测试报告

- status: review
- owner: payhon
- last_updated: 2026-12-18
- related_feature: FEAT-0012
- version: v0.1.0

## 1. 测试范围
- 后端：属性历史写入、历史查询 long/wide、导出任务状态流转、下载状态更新、越权拦截。
- 前端：页面布局交互、长宽表切换、异步导出提示、WS 通知提醒与下载移除。

## 2. 结果
- [x] `cd backend && go test ./internal/service ./internal/api ./internal/storage ./pkg/global ./router/apps ./initialize ./internal/middleware`
  - 结果：通过（2026-03-09）。
- [ ] `cd backend && go test ./...`
  - 结果：失败（已知环境依赖问题，`backend/test/pg_test.go` 报“未知环境”并触发 DB nil panic，非本功能回归引入）。
- [x] `cd frontend && pnpm typecheck`
  - 结果：通过（2026-03-09）。
- [ ] `cd frontend && pnpm lint`
  - 结果：未执行全量（仓库存在大量历史 lint 存量问题，不作为 FEAT-0012 阻塞项）。
- [x] `cd frontend && pnpm eslint src/views/bms/battery/history/index.vue src/layouts/modules/global-header/components/export-message-center.vue src/hooks/business/use-bms-history-export-notice.ts src/utils/common/ui-permission.ts src/layouts/modules/global-header/index.vue src/service/api/bms.ts src/router/routes/index.ts --max-warnings=0`
  - 结果：通过（2026-03-09）。
- [x] `cd backend && go test ./internal/service`
  - 结果：通过（2026-06-04），覆盖宽表字段过滤 helper。
- [ ] 手工链路：创建任务 -> 完成通知 -> 消息提醒 -> 下载 -> 列表移除
  - 结果：待联调环境执行。
- [x] 双语表头 helper：已知 identifier、中文名称、英文名称、缺失名称和数据类型标签
  - 结果：`cd backend && go test ./internal/service` 通过（2026-08-20）。
- [ ] 在线表格与 Excel 表头一致性
  - 结果：待联调环境分别导出长表/宽表并打开文件核验。

## 3. 风险记录
- 宽表采用固定的核心遥测列。验收需覆盖 4G 与蓝牙不同上报字段造成的缺测及同秒异毫秒样本。
- WebSocket 弱网重连需观察稳定性与重复消息处理。
- `go test ./...` 依赖本地数据库与 `run_env` 配置，需在联调环境按测试说明补齐。

## 4. 2026-11-17 宽表回归

- [x] 本地隔离 PostgreSQL 14 环境执行 `go test ./internal/service ./internal/bmsbridge ./internal/bms/status ./internal/uplink ./internal/storage -count=1`。`FJBMS_HISTORY_TEST_POSTGRES_DSN` 指向测试实例，集成测试使用临时表。
- [x] 回归覆盖 4G 分帧、纯属性行、快照、空值及无效数据、别名优先级、`0` 与 `false`、同秒独立采样、越页和租户范围。蓝牙与 4G 表头一致，长表仍可查询原始属性。
- [x] 读取实际生成的宽表 Excel，校验列顺序、记录数、各行显示值和 Pack 电压的数值类型。
- [ ] 使用客户的 4G 板、蓝牙板和原始报文核对分帧。线上查询验证见下节，导出通知及下载链路待验收。

## 5. 2026-11-18 生产后端验证

- [x] `go test ./internal/service ./internal/api ./router/apps -count=1` 通过，路由包完成编译检查。
- [x] `fjbms-backend` 为 `active/running`，PID `188086`，`NRestarts=0`。本机 `/health` 的 HTTP 与业务码均为 200，公网匿名历史接口返回预期的 401。复核时进程保持健康。
- [x] 浏览器使用生产现有的登录会话和 4G 设备查询 11 月 17 至 18 日存量历史。长表返回遥测，宽表由 37 列收敛到 22 列（含时间列）。首屏 20 行无纯属性行，Pack 总电压仅一列且有效值均为一位小数。
- [x] 自服务启动时起的应用日志未见 panic 或 fatal。启动记录有 1 次既有的 `alarm_config already exists`，健康检查和历史查询均通过。
- [ ] 使用生产账户创建宽表 Excel 导出任务并复核通知、下载和工作簿。文件生成、表头和数值类型已在本地 PostgreSQL 回归中验证。

## 6. 2026-11-18 4G 宽表 5 秒合并回归

- [x] 在隔离的 PostgreSQL 14 容器中设置 `FJBMS_HISTORY_TEST_POSTGRES_DSN`，执行 `go test ./internal/service ./internal/api ./router/apps ./internal/bmsbridge ./internal/bms/status ./internal/uplink ./internal/storage -count=1` 通过。
- [x] 验证互补帧、恰好 5000 毫秒合并、5001 毫秒另起一行、最新有效值及同毫秒别名优先级。覆盖零值与布尔值、查询范围与租户过滤、属性和无效遥测过滤、跨页与越页、其他类型按毫秒成行，以及长表的原始记录。
- [x] 读取实际生成的宽表 Excel，验证合并后的时间、各字段值和 Pack 电压单元格与网页查询口径一致。

## 7. 2026-11-18 4G 宽表 5 秒合并生产验证

- [x] 17:25:48（UTC+8）启动 `fjbms-backend`，复核 `active/running`、`NRestarts=0`、运行中二进制 SHA-256 与发布产物一致。
- [x] 后端 `/health` 返回 HTTP 200 与业务码 200，公网匿名历史接口返回 HTTP 401。复核时 systemd 日志未见 panic 或 fatal。
- [x] 生产配置及 SQL 文件按部署前指纹校验通过。
- [x] 用同版后端代码连接生产数据库，只读核对截图设备 16:22:46 至 16:22:52（UTC+8）的历史。`16:22:48.361` 的状态帧和 `16:22:49.253` 的电芯帧合为一行，行时间 `16:22:49.253`，告警数量 `0`、环境温度 `20°C`、平均单体电压 `3289 mV`。长表保留两帧的原始时间戳。
- [x] 使用同一生产样本生成临时宽表 Excel，读取工作簿确认只有一条数据行，时间和各列值与宽表查询一致。
- [ ] 生产后台当前浏览器会话需要登录，网页登录后的宽表展示、导出通知与下载待核对。

## 2026-12-18 提交前验证

- 隔离 PostgreSQL 14 中执行后端 7 个相关包的测试/编译检查通过；`TestBMSHistoryWideQueryAndExport` 实际运行通过，覆盖分帧合并、5000/5001 毫秒边界、标准字段与别名、零值/布尔值、分页、租户范围和实际 Excel 内容。`gofmt` 与差异空白检查通过。
- 本次仅提交并推送仓库，未部署后端、修改生产数据库、复核历史生产健康记录或执行线上通知/下载验收。上述 2026-11-18 部署记录保留为历史证据。
- 测试使用本机临时容器和临时表，测试完成后已移除该容器。
