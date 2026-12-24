# FEAT-0082 技术设计

- status: review
- owner: payhon
- last_updated: 2026-12-21
- related_feature: FEAT-0082
- version: v0.1.0

## 1. 方案概览

全局与各厂配置按租户和 App 隔离。服务端根据当前持有方查找配置，客户端负责蓝牙与前台状态、第三方网页加载和计时。公共单页、首页批量连接与电池详情接口保持兼容。

## 2. 接口与数据结构

- `app_popup_configs` 在 `68.sql` 和初始化脚本中定义。全局使用空 `pack_org_id`，同一租户与 App 只能有一条。指定厂记录按租户、App、厂商唯一。厂级无行表示继承，有记录时 `custom` 和 `off` 分别表示独立和关闭。
- 管理端 `GET/PUT /api/v1/app_content/popup` 必传 `scope=global|pack` 和 `app_id`（apps.id）。指定厂传 `pack_org_id`。PUT 使用 JSON，指定 `mode=inherit|custom|off`，全局禁止 inherit。启用时选择 `content_type=image|h5`，二选一提交 `image_url` 或 `h5_url`，`duration_seconds` 为正整数，默认 3。响应包含编辑值及 `effective` 生效摘要。
- App 登录后请求 `GET /api/v1/app/content/popup?appid=…&device_id=…`。按运行时 AppID 精确匹配。返回 `data.show`、内容类型、对应地址、展示秒数。仅 H5 需要 `item_uuid`。无有效配置时返回 `show=false`。
- 以 `https://example.com/popup?from=app#offer` 和虚构序列号 `SN 01/2` 为例，App 打开的地址为 `https://example.com/popup?from=app&item_uuid=SN%2001%2F2#offer`。服务端收到的查询只有 `from` 和一个 `item_uuid`，片段留给网页。清除已有的同名项，保留其他参数的编码和顺序。后续链接不主动追加标识。

## 3. 关键流程

1. 管理端复用应用选择器和图片素材选择器。通过 `getOrgList` 分页列出本租户正常状态的 PACK 厂。切换应用、范围或厂商时忽略过期响应。H5 预览显示目标域名，用 `DEMO-001` 替换原序列号，保存仍提交配置地址。全局关闭不覆盖独立启用的厂。
2. 先校验设备查看权限，再从 `device_batteries.owner_org_id` 直接匹配 PACK 或在同租户组织树中向上查找最近 PACK。找不到时使用全局。关闭或内容无效时跳过。
3. App 仅在电池详情页可见且确认有效蓝牙连接时触发。内存以租户、账号和设备标记本次启动已展示记录，独立于连接缓存。只在前台展示成功时消耗机会。加载时防重入，离页、断开或换账号时取消。
4. 内部图片等比展示。外部网页由受限原生 Webview 承载，加载完成并显示后开始计时。遮罩和关闭按钮在网页范围外由 App 控制。外链点击后销毁弹窗并单独打开网页，返回不重弹。页面加载完成不保证第三方异步图片已经绘制。

### 蓝牙状态与页面生命周期

- `pages/device-battery/useBatteryDetail.ts` 复用已有的 UUID 探测或第一帧有效蓝牙状态。检查实际连接的 MAC 与详情电池一致，排除 `AA` 仪表透传。无需增加读写命令。
- 双模电池可能在首页已经连上蓝牙，详情通过 4G 通信。`pages/home/home.vue` 只记录本次新建的物理连接，绑定当前账号、电池和蓝牙缓存对象。详情页只读核验该连接，不续期、不改变通信选路。4G 还在连接或离线不妨碍已有蓝牙生效，旧缓存、断开或身份不符时不采用该记录。
- `common/ble-popup/session.ts` 在内存中按租户、账号和设备使用 `pending` 与 `shown`。响应到达和组件报告展示时复核身份。离页、切后台或断开即取消和清理。空配置、超时和资源加载失败在当前页面停止，重新进页可重试未展示的内容。
- `service/app-popup.ts` 单独设置平台请求超时 5 秒。`components/battery-popup/battery-popup.vue` 资源等待上限 10 秒，等待期不遮挡详情。图片按原比例缩放，H5 采用约 350∶290 的视口。卡片宽度最多占可用宽度的 83%，上限 420 px，并为关闭按钮留出高度。
- `common/ble-popup/webview.ts` 隔离外部页面。首屏允许 HTTPS 跳转，加载完成后采用触摸生效的导航拦截。普通 HTTPS 链接通过事件通道交给 `pages/webViewPage/popup-link.vue`，等待上限 15 秒。第三方应使用普通链接，脚本跳转、重定向及新窗口行为需以真机为准。原生接口见 [DCloud Webview 参考](https://www.html5plus.org/doc/zh_cn/webview.html)。

## 4. 安全与权限

只允许管理员维护本租户配置。弹窗接口要求登录用户的 `x-token`，拒绝单独使用 API Key。管理端写操作保留审计元数据并过滤正文，响应使用 `private, no-store`。H5 要求 HTTPS，平台请求与外网页面隔离，不向第三方发送平台登录头或注入 5+ 能力。弹窗逻辑不记录完整 URL 和序列号。图片不附加序列号，缺少正式序列号时跳过外部 H5。第三方服务会接收电池序列号，配置前应核实域名和数据使用范围。

## 5. 测试策略

后端覆盖租户、角色、调拨和三态，隔离 PostgreSQL 验证约束。Web 验证表单与回显。App 验证生命周期与 URL、超时、关闭竞争，双端真机另验原生层级、重定向、链接返回与蓝牙刷新。

## 6. 兼容性与迁移

当前启动迁移版本上限为 28。目标库单独核验新迁移，禁止为本功能跳升版本连带重放历史脚本。新版本遇到旧接口不可用时安静跳过。旧客户端无新增调用。
