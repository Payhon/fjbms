# FEAT-0082 App 蓝牙连接弹窗发布说明

- status: review
- owner: payhon
- last_updated: 2026-12-23
- related_feature: FEAT-0082
- version: v0.1.0

## 1. 发布内容

新增管理员弹窗配置、按当前 PACK 厂返回内容的接口以及原生 App 电池详情弹窗。2026-12-23 已按授权发布后台前后端，未启用实际弹窗。移动端仅将 1.2.6（126）递增至 1.2.7（127），未打包、上传或发布。

### 生产记录

- 批次 `prod-0081-0082-20261223_141230`，含 FEAT-0081 和 FEAT-0082。北京时间 14:18:05 完成 SQL 68，14:18:25 启动新后端，14:19:09 完成 Web 切换。公网入口为 [富嘉 BMS 云平台](https://cloud.fjiaenergy.com/)。[测试报告](03-test-report.md)记录了各项校验和已知启动日志。
- 服务端备份目录为 `/www/fjia/backups/fjbms/backend/prod-0081-0082-20261223_141230/`。原二进制为 `fjbms`，`public-schema.dump` 只含 public 结构。未替换运行配置。
- Web 备份目录为 `/www/fjia/backups/fjbms/frontend/prod-0081-0082-20261223_141230/`。原站点归档为 `frontend.tar.gz`，保留原入口 `index.html` 和新文件清单 `new-web.sha256`。原静态文件仍可用。如需回退，先恢复原入口，再按需恢复旧后端并重启服务。两处备份均已通过 SHA-256 校验。
- 新后端 SHA-256 为 `91644482ef37f08f6f24d65547e29bacc2a99884f02e0ebfb9a11c634dbe72d5`。新首页 SHA-256 为 `aba6385d6bf8efa85778e8231c5de63a47815b7ba9cee96468b3982443753ddb`。

## 2. 影响范围

- Go 服务依赖 PostgreSQL 新表 `app_popup_configs`。配置与用户现有的电池信息、质保及历史数据分开存放。旧 App 不调用新接口。
- Web 入口为「App 管理 → 内容管理 → 弹窗管理」。系统或租户管理员按应用设置全局内容及厂级覆盖。关闭全局后，独立启用的厂仍可展示。
- 原生 App 支持单张图片及 HTTPS 网页。每次冷启动同一租户、账号、设备最多展示一次。微信小程序无该入口。无需固件升级。

## 3. 升级步骤

1. 在目标环境核对现有迁移记录，以及 `apps`、`orgs`、`org_closure`、`devices`、`device_batteries` 和绑定表结构。确认 `owner_org_id`、`item_uuid`、`bms_comm_type` 已存在，运行时 AppID 与后台选择的应用匹配。
2. 按目标环境变更流程备份，针对已初始化的库单独执行 [backend/sql/68.sql](../../../../backend/sql/68.sql)。检查下列查询返回新表、两个条件唯一索引及对应条件。核对外键删除策略与内容约束。现有 `VERSION_NUMBER` 为 28，不能依赖服务启动自动应用 68，也不要直接改为 68 触发历史迁移重放。全新环境的 `1.sql` 另依赖 TimescaleDB。
3. 先更新服务，在测试租户用登录账号验证管理接口与 App 查询。无配置应返回 `show=false`。接着更新 Web，在指定测试 PACK 厂配置内部图片，验证上传路径能从 App 访问。全局保持关闭。
4. 在测试 App 上核实蓝牙连接、关闭、重连、冷启动和调拨。外部 H5 先用受控域名和虚构序列号，核实初始 GET、跳转及实际可见时长。双端验收通过后再安排客户端发布及正式内容启用。
5. 上线后按接口状态码、耗时及图片加载情况检查。避免在日志中记录完整地址、序列号和登录头。变更内容不会重置本次运行的已展示记录。

```sql
SELECT to_regclass('public.app_popup_configs');
SELECT indexname, indexdef
FROM pg_indexes
WHERE schemaname = 'public' AND tablename = 'app_popup_configs'
  AND indexname IN ('uk_app_popup_global', 'uk_app_popup_pack');
```

## 4. 回滚步骤

- 单个厂暂停时在对应 App、PACK 厂下保存「关闭弹窗」。恢复「跟随全局」会删除该厂覆盖记录。两种操作均会清除原独立内容，应提前保留原素材和配置。
- 全部停用时按 App 同时关闭全局及独立启用的厂。已加载的弹窗可以手动关闭或等计时结束。可通过下列只读查询核实仍启用的范围，不输出 URL。
- 需要回滚版本时先停用内容、回退 Web，再回退服务。已安装的新 App 遇到旧接口不可用时会跳过弹窗。若问题局限于原生界面，回退或修复客户端。保留新增表、索引和素材，不影响原电池数据。

```sql
SELECT tenant_id, app_id, pack_org_id
FROM public.app_popup_configs
WHERE mode = 'custom'
ORDER BY tenant_id, app_id, pack_org_id;
```

## 5. 已知问题

第三方会收到正式电池序列号，需选择可信的 HTTPS 页面。H5 加载完成后再异步拉取海报，可能缩短海报实际可见时间。建议首屏直接提供主要内容及普通 HTTPS 链接。登录联调、存储访问、双端原生层级和蓝牙验收情况见[测试报告](03-test-report.md)。
