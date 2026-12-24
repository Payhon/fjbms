# FEAT-0082 App 蓝牙连接弹窗测试报告

- status: review
- owner: payhon
- last_updated: 2026-12-23
- related_feature: FEAT-0082
- version: v0.1.0

## 1. 测试范围

按已确认的实施方案检查配置权限、全局与 PACK 厂优先级、设备归属、App 展示条件、H5 参数及异常恢复。功能测试使用模拟或隔离数据。12 月 23 日生产变更单独记录，未下发设备指令。

## 2. 测试环境

- 后端使用 Go 1.24.5、SQLite 和临时 PostgreSQL 14.20。Gin 测试使用预置登录身份、实际路由、租户中间件、审计和统一响应格式。
- 管理端使用 pnpm 10.8.0、Vue、Chrome 与模拟 HTTP 响应。构建在隔离副本中完成。
- 移动端使用 Vue 3、TypeScript、Node、HBuilderX 5.26 自带 Node 和 uni-app 编译器。从隔离副本构建 `app`、`mp-weixin`。组件测试以模拟的原生窗口和可控时钟执行实际组件脚本。
- Chrome 布局测试编译实际弹窗模板和样式，以浏览器图片适配器模拟 uni-app 的加载事件并替代原生图标。H5 请求检查使用本地拦截的 HTTPS 测试页面，未联系第三方。

## 3. 用例结果

| 编号 | 本次验证 | 结果与边界 |
| --- | --- | --- |
| 01 权限 | 系统及租户管理员、普通用户、组织用户、无用户令牌、跨租户、跨 App、设备解绑、组织可见范围 | Go 服务和路由通过。真实 Redis 登录会话待验 |
| 02 管理表单 | 切换 App 和厂商、取消旧请求、图片上传回显、地址与秒数、中英文及短窗口 | 5 项表单单测、首轮 27 项浏览器模拟通过。补测预览只带 `DEMO-001`，提交保留原配置 |
| 03 优先级 | 全局启用或关闭与厂级跟随、独立、关闭共六种组合 | 服务端和模拟页面通过。厂级关闭不回退，独立内容可在全局关闭时显示 |
| 04 归属 | 直接持有、经销商、上级层级、调拨、停用、同深度冲突、无归属 | 隔离数据通过。调拨后使用新持有方，无明确厂商时按全局处理 |
| 05 连接 | 首页自动连接两块电池，进入对应详情才发请求。双模电池云端连接中、在线、离线与蓝牙断线 | 模拟通过。无实际蓝牙连接的 4G、旧缓存、仪表、其他账号和错误 MAC 均不触发 |
| 06 去重 | 断开再连、回前台、重进、相同账号再次登录、冷启动、OTA 期间抑制 | 模拟通过。重启后可再展示。真实升级恢复与锁屏待验 |
| 07 并发 | 同一电池同时请求、切账号、换电池、离页后响应到达、令牌变化 | 模拟通过。不会覆盖新页面或错误标记已展示 |
| 08 图片 | 显示后默认 3 秒、点击无跳转、按钮关闭、倒计时竞争、等比缩放 | 组件模拟通过。320×568、393×852、768×1024 和 720×360 的按钮均可见，点击区域 48×48 px |
| 09 H5 请求 | 特殊字符、原有参数编码、重复同名项、片段、序列号为空 | App URL 函数与 Chrome 拦截通过。初始 GET 只有一个 `item_uuid`，无业务鉴权头，后续链接未追加序列号 |
| 10 H5 操作 | 首次加载、重复加载事件、非法链接、独立跳转、早到或迟到的导航事件、计时清理 | 原生窗口替身通过。真实双端手势、重定向、脚本跳转、新窗口、返回键和侧滑待验 |
| 11 中断 | 超时、加载失败、请求拒绝、切后台、断开或卸载时取消 | 模拟通过。每次关闭只释放一次，无持续重试。真机数据刷新待验 |
| 12 兼容性 | BLE 重连、仪表恢复、扫码路由、两种构建目标 | 回归通过。App 包含请求、卡片和外链页面，小程序未发现这些代码。旧版 App 运行待验 |

### 数据库与构建

- 在临时 PostgreSQL 原样执行 `68.sql` 两次。16 个并发写入最终仅有一条全局和一条厂级记录。条件唯一索引、无效内容与时长约束、删除厂商和删除 App 的级联清理通过。临时实例已关闭并清理。
- 核对 `1.sql` 新增定义与 `68.sql` 一致，隔离验证相关 DDL。完整初始化脚本在普通 PostgreSQL 上因已有 TimescaleDB 函数 `create_hypertable` 缺失而中断。
- Web 生产构建通过。显式执行 `vue-tsc` 仍有 1,780 条既有诊断，与开发前一致，弹窗相关文件无新增。受影响文件 ESLint 无错误，有 22 条既有警告。
- 移动端 6 项组件及 URL 用例、连接与会话脚本、4 个 BLE 和入口回归脚本、TypeScript、App 及微信小程序编译通过。小程序编译有 6 条既有鸿蒙兼容提示。未签名打包或安装到设备。

### 复核命令

各组在对应子仓库执行。PostgreSQL 用例使用独立临时库设置 `FJBMS_POPUP_TEST_POSTGRES_DSN`，未设置时跳过。历史回归另使用 `FJBMS_HISTORY_TEST_POSTGRES_DSN`。

```sh
# backend
go test ./docs ./internal/model ./internal/api ./internal/service ./internal/middleware ./router/apps -count=1
go test ./internal/service ./router/apps -run '^TestPopup' -count=1

# frontend
pnpm exec tsx --test src/views/app_manage/content/components/popup-form.test.ts
pnpm exec vue-tsc --noEmit --skipLibCheck
pnpm build

# fjbms-uniapp
node --test components/battery-popup/battery-popup.test.js
node common/ble-popup/session.test.js
node common/ble/ble-reconnect-progress.test.js
node pages/device-battery/instrument-session-recovery.test.js
node common/device-provision/ble-search-entry-route.test.js
node common/device-provision/scan-routing.test.js
./node_modules/.bin/tsc --noEmit --pretty false
```

### 截图证据

管理端使用模拟接口，见[全局图片](screenshots/image.png)、[厂级 H5](screenshots/pack.png)及[英文界面](screenshots/en.png)。移动端为独立组件在浏览器的模拟布局，见[小屏](screenshots/card-320.png)及[常规屏](screenshots/card-393.png)。

### 2026-12-23 生产核验

| 项目 | 观察结果 |
| --- | --- |
| 发布前回归 | Go 服务和路由等相关包、8 项 Web 单元测试、Linux amd64 及 Web 生产构建通过 |
| 生产迁移 | PostgreSQL 14.12、TimescaleDB 2.15.1。独立执行 SQL 68 后有 1 个主键索引、2 个条件唯一索引、2 个外键和 3 个检查约束，配置行数为 0 |
| 后端 | 新进程与本次构建 SHA-256 一致，服务 active/running，NRestarts=0。本机 9999 端口的 /health 返回 JSON 200。新接口在更新前返回 404，更新后本机与公网匿名 GET 均返回 401 |
| Web | 服务器逐项核对全部 547 个文件，公网首页及 8 个资源哈希一致。隔离浏览器可打开登录页，账号、密码和图形验证码输入框可见。原站点域名验证文件校验一致 |
| 移动端 | 解析带注释的 manifest 并与原配置深度比较，改动只有 versionName 和 versionCode，值为字符串 1.2.7 和整数 127 |

已知启动日志与 [FEAT-0049](../FEAT-0049-bms-4g-mobile-cloud-detail/04-release-note.md) 一致。生产 `sys_version` 原为空，启动检查尝试原有 `1.sql` 时发现 `alarm_config` 已存在，事务回滚。复核版本表仍为 0 行，SQL 68 的表和索引存在，启动窗口无 panic 或 fatal。未改历史版本记录。

## 4. 缺陷与风险

1. 当前没有接入可用的 Android、iOS 测试真机和测试电池。需核实首页多设备顺序、实际缓存释放、切换后台、重启与原生网页层级。记录设备系统、App 版本、录屏和关闭后的蓝牙刷新。
2. 测试租户仍需使用真实登录链路，检查同一电池调拨至另一 PACK 厂及门店后的内容，验证文件服务和受控 H5 的实际请求。第三方若在页面加载后才异步获取海报，应另核对可见时长。
3. 需在目标版本的 TimescaleDB 环境复核完整新库初始化。现有业务库升级使用独立迁移，见[发布步骤](04-release-note.md)。

## 5. 结论

生产后端和 Web 已更新，弹窗未启用。保留 `review`，待登录后业务验证及 Android、iOS 真机验收。尚未发布移动客户端。
