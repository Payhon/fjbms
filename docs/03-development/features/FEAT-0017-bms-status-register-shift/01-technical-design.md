# FEAT-0017 BMS 状态寄存器地址调整、移动端保护状态卡片与旧板兼容读取 - 技术设计

- status: in_progress
- owner: payhon
- last_updated: 2026-11-17
- related_feature: FEAT-0017
- version: v0.1.0

## 1. 设计概览
- 协议主文档以 `doc/oriigin/device_comm_protocol_basic.md` 为依据，将主维护副本中的 `0x12D~0x135` 区间更新为最新定义。
- 后端 `status_parser.go` 将保护状态读取地址改为 `0x12F`，同时增加 `totalDischargeCapacityRaw` 对 `0x12D~0x12E` 的读取。
- Frontend 与 UniApp 共用同一套协议建模思路，Web 端 `status-parser.ts`、`types.ts`、`param-registry.ts` 也同步新增总放容量字段并后移保护状态地址。
- UniApp `status-parser.ts` 与 `types.ts`、`param-registry.ts` 同步新增总放容量字段，并将保护状态读取地址后移。
- 设备详情仪表页顶部状态入口按只读状态寄存器判断：
  - 故障：`0x131` 失效状态；
  - 告警：`0x134~0x135` 告警状态；
  - 保护：`0x12F~0x130` 保护状态。
- `0x4xx` 为读写配置项，只影响阈值、延时等配置，不参与故障/告警/保护入口显示判断。
- UniApp 仪表盘保护卡片直接显示已触发的保护名称，多项时可展开查看其余项目。
- 仪表盘温度区复用 `status.temperature.cellTempsC`，按 `meta.cellTempCount` 对应的数组长度动态渲染 `T1...Tn` 电芯温度行。
- UniApp 与 Frontend Web `BmsClient.readAllStatus()` 不再依赖一次性连续读取整个状态区，而是按协议感知拆成两段：
  - 第一段固定读取 `0x100~0x134`，数量为 `0x35`（53）个寄存器；
  - 额外尝试读取 `0x135`，用于补齐 `0x134~0x135` 告警状态 32BIT 的高 16 位；
  - 第二段固定从 `0x141` 读取到动态状态区末尾；
  - 中间未读取的 `0x136~0x140` 缺口以零值回填，若旧板不支持 `0x135` 则 `0x135` 也按零值回填，供 `parseStatusRegisters()` 继续按连续地址视图解析。

## 2. 数据结构调整
- 后端：
  - `backend/internal/bms/status/types.go`
  - `backend/internal/bmsbridge/flatten.go`
- UniApp：
  - `fjbms-uniapp/common/lib/bms-protocol/types.ts`
  - `fjbms-uniapp/common/lib/bms-protocol/param-registry.ts`
  - `fjbms-uniapp/common/lib/bms-protocol/client.ts`
  - `fjbms-uniapp/pages/device-battery/useBatteryDetail.ts`
  - `fjbms-uniapp/pages/device-battery/components/dashboard-tab.vue`
- Frontend：
  - `frontend/src/common/lib/bms-protocol/types.ts`
  - `frontend/src/common/lib/bms-protocol/param-registry.ts`
  - `frontend/src/common/lib/bms-protocol/client.ts`
  - `frontend/src/views/device/details/modules/bms-panel/index.vue`

## 3. 读取链路方案
- `readAllStatus()` 先读取 `0x100` 获取 `S/N`，用于计算动态区末尾地址。
- 状态区动态末尾地址仍按现有协议推导：
  - `0x141` 起为电芯电压区；
  - 后续依次为电芯温度、硬件型号、电池组编号、板码、蓝牙 MAC。
- 组包方式：
  - 第一次读取 `0x100~0x134` 共 `0x35`（53）个寄存器；
  - 单独尝试读取 `0x135` 作为告警状态高 16 位；
  - 第二次读取 `0x141~lastAddr`；
  - 在内存中构造从 `0x100` 开始的连续 `Uint16Array`；
  - `0x136~0x140` 使用默认 `0x0000` 占位，不对外暴露新的兼容类型；
  - 若 `0x135` 单寄存器读取失败，则仅该高位告警字按默认值处理，整体状态读取继续走旧板兼容链路。
- 这样既可以绕过旧板未实现的中间寄存器，又能在新板支持 `0x135` 时完整解析 `0x134~0x135` 告警状态 32BIT。

## 4. UI 方案
- 保留仪表盘顶部故障/告警/保护提示入口，用于快速查看当前激活项。
- 顶部入口显示规则：
  - “故障”只统计 `status.failureStatus` 中为 `true` 的位；
  - “告警”只统计 `status.alarmStatus` 中为 `true` 的位；
  - “保护”只统计 `status.protectionStatus` 中为 `true` 的位；
  - 不读取参数设置页 `0x4xx` 配置项，也不把保护状态并入故障入口。
- 移除开关网格中的“保护状态”开关，避免与独立保护卡片重复。
- UniApp 保护状态卡片：
  - 复用状态解析器的保护位顺序，取值为 `true` 的项并使用已有 i18n 名称。
  - 头部优先显示第一项。其他激活项进入可折叠列表，触发项不足两项时收起列表。
  - 保护位已读取且均未触发显示“无”。无实时保护位或云端只有摘要时留空。
  - 应用现有整卡权限，继续使用当前设备详情的状态来源。
- 温度区域：
  - 保留 `MOS温度` 与 `环境温度` 两个固定行。
  - 从 `cellTempsC[0]` 开始依次渲染为 `T1：电芯温度`、`T2：电芯温度` 等。
  - 不再回退为单一电芯温度文案，避免与实际电芯温度数量不一致。

## 5. 验证策略
- 后端执行定向 `go test`，确保本次修改未破坏编译。
- UniApp 执行 `tsc --noEmit` 进行类型验证。
- UniApp 与 Frontend Web 协议层重点验证：
  - 第一次读取数量为 `0x35`（53）个寄存器，不跨过 `0x135` 连续读取；
  - `0x135` 单寄存器读取成功时可补齐告警高 16 位；
  - `0x135` 单寄存器读取失败时不影响旧板兼容状态轮询；
  - `0x135` 可选读取结果与 `0x136~0x140` 回填后，`parseStatusRegisters()` 不抛地址越界异常；
  - `0x141` 之后的动态区身份信息、电芯电压与温度解析保持不变。
- Frontend 执行 `pnpm typecheck`，确保 Web 端面板和协议类型改动可编译。
- 手工验收关注：
  - `0x4xx` 配置项开启但 `0x1xx` 状态位未触发时，顶部故障/告警/保护入口不显示。
  - `0x131`、`0x134~0x135`、`0x12F~0x130` 分别触发时，只显示对应入口。
  - 保护位缺失、全关、单项和多项触发的摘要、展开和列表。
  - 云快照键顺序变化时标题使用相同协议顺序，多项降为单项后可重新展开。
  - 顶部保护提示入口与卡片展示口径一致。
  - 电芯温度数量为 `0/1/多路` 时温度区行数和标题序号正确。
  - 旧款 BMS 板蓝牙设备详情不会因跨过 `0x135~0x139` 而出现轮询失败或整屏空状态。
