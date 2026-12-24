# FEAT-0081 测试报告

- status: review
- owner: payhon
- last_updated: 2026-12-23
- related_feature: FEAT-0081
- version: v0.1.0

## 后端

- Go 1.24.5 下执行 `go test ./docs ./internal/model ./internal/api ./internal/service -run 'BatteryList|BatteryWarranty|Warranty|BMSHistory' -count=1` 通过。SQLite 内存库验证人工起始日期优先、存量记录回退、未激活空值、保留原到期日及 MES 响应兼容。
- 在临时 PostgreSQL 14.20 上设置 `FJBMS_HISTORY_TEST_POSTGRES_DSN`，以 `TZ=UTC go test ./internal/service -run BMSHistory -count=1 -v` 运行历史数据测试，7 项通过，无跳过。4G 长表与宽表可读取跨 366 天的两个端点，排除结束后 1 毫秒的记录。覆盖宽表合并与 Excel 内容。
- 普通年、闰日、东八区跨日及 31 天导出边界通过。恰好上限可用，多 1 毫秒拒绝。超限在设备查询和创建任务前返回参数错误。

## Web

- 在 UTC、Asia/Shanghai、America/Los_Angeles 三个时区分别运行 `pnpm exec tsx --test src/views/bms/battery/history/range.test.ts`，三组用例均通过。
- Playwright 在 Chrome 中挂载实际列表、历史页面和 Naive UI 组件，使用本地模拟数据。质保开始时间显示人工日期、激活日期回退值或 `--`。保留原激活时间列。中英文列名正确。
- 用本地 HTTP 模拟接口验证长表及宽表查询 2026-01-01 至 2027-01-01 成功，超 1 秒不发请求。超过 31 天导出有提示且无 POST，恰好 31 天发送一次 POST。模拟延迟 1.9 秒，改选超限日期后，旧请求被取消，无误报或旧行回填。
- pnpm 10.8.0 在隔离副本执行 `pnpm build` 通过。改动范围 ESLint 无错误，共用请求文件有 4 条原有未使用参数警告。项目的 `pnpm typecheck` 脚本在当前 shell 中返回成功，但其 `set` 写法未实际执行类型检查，另行显式执行 `pnpm exec vue-tsc --noEmit --skipLibCheck --pretty false`。按文件、位置及错误代码与基线比对，诊断由 1781 条降至 1780 条，历史页时间列类型错误已消除，改动文件无诊断。

## APP 与微信小程序

- `node pages/my/warranty/warranty-card.test.js` 通过。实际模板渲染验证型号、序列号、激活日期、联系人、空列表与卡片开关，质保时长和到期日均不显示。
- 用项目 TypeScript 编译器以 CommonJS、ES2020 编译并运行 `common/lib/bms-protocol/history-parser.test.ts`，地址 23 单独置位 BIT1、BIT3 的解析和中英文文案均正确。`tsc --noEmit --pretty false` 通过。
- HBuilderX 编译器对质保页的 Vue、Sass 和小程序 WXML 检查通过。

## 2026-12-23 生产核验

Go 相关包回归、Web 查询与弹窗共 8 项单测以及生产构建通过。生产后端健康检查返回 200，公网登录页可用。核验线上质保、历史查询相关资源和本次 Web 产物一致。未使用客户账号查询设备或触发导出。详见[同批发布核验](../FEAT-0082-app-ble-popup/03-test-report.md)。

## 验收边界

待真实账号与 iOS、Android、微信真机验收。未执行全年高频数据压测、线上导出通知和下载验证。Web 存量类型错误仍需另行处理。
