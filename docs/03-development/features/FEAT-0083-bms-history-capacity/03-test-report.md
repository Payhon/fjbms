# FEAT-0083 历史容量测试报告

- status: review
- owner: payhon
- last_updated: 2026-12-24
- related_feature: FEAT-0083
- version: v0.1.0

## 1. 测试范围

从微信小程序模拟蓝牙采样开始，核对上报、入库、历史查询、Excel 和后台页面。回归正常零值、缺测、旧端快照、4G 分组、时间限制及旧服务重试。

## 2. 测试环境

本地 HBuilderX 5.26、Node.js、Go、Gin、独立 PostgreSQL 14.20、Chrome。用模拟寄存器输入驱动现有协议解析与轮询队列，导出两条 `wxmp` 请求。Gin 测试使用模拟租户管理员身份和临时表。页面运行真实 Vue 组件，将本地接口返回的 JSON 作为请求响应，设备列表和权限使用模拟数据。模拟采集不涉及生产环境和客户电池。生产发布核验单独记录如下。

## 3. 用例结果

| 蓝牙样本或旧记录 | SOC (%) | 设计容量 (mAh) | 剩余容量 (mAh) | 满充容量 (mAh) |
| --- | ---: | ---: | ---: | ---: |
| 第一帧，带快照 | 72.5 | 100000 | 65535 | 90000 |
| 第二帧，相隔 2 秒且无快照 | 0 | 100000 | 0 | 90000 |
| 旧记录，只有同毫秒的有效快照可用 | 12 | 50000 | 0 | 49999 |
| 旧记录，快照损坏 | 13 | - | - | - |

- 两次轮询合计 10 次原有蓝牙读取。检查了 32 位容量、零值、无效值以及旧服务拒收新增字段后保留时间戳重试。移动端四组 Node 测试和 TypeScript 检查通过，微信小程序与 App 均编译成功。
- 两条请求依次发送给本地上报接口，再重放首条。宽表无重复行，实时剩余容量仍为 0。长表检出 6 个实际容量点。旧端没有独立容量点的已有记录只在宽表补足。已核对未知字段的错误码和消息。
- 使用微信小程序模拟上报通过 22 项 Go 服务测试。使用内置样例复测服务、API 和应用路由三个包的 117 项测试，均通过且无跳过。状态解析包测试和 Go 构建通过。覆盖按租户、设备、时间隔离，旧端上报、别名、分页、4G 合并、Excel 长宽表回读、查询一年与导出 31 天的边界。用 55,000 条模拟遥测检查查询计划，旧端页按唯一索引取快照，三项齐全的新端页跳过快照索引扫描。
- Web 5 项单测、涉及文件的 ESLint、生产构建通过。浏览器核对中英文表头、长宽表值、窄屏和旧格式响应。查看本地回放的[历史宽表](screenshots/history-wide.png)及[历史长表](screenshots/history-long.png)。

### 跨端复测

在项目根目录执行以下命令前，将 `FJBMS_HISTORY_TEST_POSTGRES_DSN` 设置为隔离测试数据库连接。测试期间使用临时表，未提供连接时相关集成测试会跳过。

```sh
set -e
: "${FJBMS_HISTORY_TEST_POSTGRES_DSN:?请设置隔离测试数据库连接}"
export FJBMS_HISTORY_TEST_POSTGRES_DSN
sample_dir=$(mktemp -d)
(cd fjbms-uniapp && FJBMS_CAPACITY_REPORTS="$sample_dir/reports.json" node pages/device-battery/instrument-session-recovery.test.js)
(cd backend && FJBMS_CAPACITY_REPORT_FIXTURE="$sample_dir/reports.json" go test -count=1 -v ./internal/service -run '^TestBMS(Capacity|History)')
```

### 2026-12-24 生产发布核验

| 检查项 | 结果 |
| --- | --- |
| 发布前测试 | 隔离 PostgreSQL 14.20 下服务、API、路由及状态解析共 119 项通过，无跳过。Web 历史和弹窗相关测试 10 项通过。Linux amd64 和 Web 生产构建成功 |
| 服务 | 新进程的 SHA-256 与构建一致。`active/running`，`NRestarts=0`。本机 `/health` 返回 200。配置文件哈希保持不变 |
| Web | 服务器核对全部 547 个文件，域名验证文件保持不变。公网首页和 8 个关键资源与构建一致，其中包含历史页面脚本。Playwright 隔离浏览器可见账号、密码、图形验证码和登录按钮，控制台无错误或警告 |
| 接口 | 公网匿名 GET `/api/v1/battery/history` 发布前后均返回 401，响应内容一致。未调用生产上报接口或查询客户数据 |
| 移动端 | 后台核验通过后解析并比对修改前后的 manifest，只有 `versionName` 和 `versionCode` 变化。新值为字符串 1.2.8 和整数 128 |

## 4. 缺陷与风险

- 全仓非增量 `vue-tsc` 仍有 1780 条既有诊断，全仓 lint 仍有 384 个错误、2677 个警告。与本次变更前的隔离副本比对结果一致，历史页未新增诊断。
- 微信小程序编译存在 6 个鸿蒙兼容性提示，Go 的 macOS 构建有第三方依赖弃用警告。未执行真机、登录后的生产业务核验和线上负载测试。
- 启动日志再次出现 `alarm_config` 表已存在（SQLSTATE 42P07）的初始化事务回滚，与[上次发布](../FEAT-0082-app-ble-popup/03-test-report.md)一致。未发现进程崩溃或异常重启。未调整数据库版本记录。复核时 `backend.log` 约 43.13 GiB，所在磁盘可用约 34 GiB，未清理或调整日志策略。

## 5. 结论

模拟采集、数据库、服务、页面和导出结果一致。生产后端与 Web 已更新，客户端仅递增版本号。保留 `review`，后续真机验证需将蓝牙电池连续两帧的容量与对应时间的后台记录逐项比对。
