# AOT3 VRAM Pool Fix — 1.04 社区更新（简体中文界面 + 原版英文界面）

> **非官方社区更新，未获原作者授权。**
>
> **截至 2026-12-29，原作者 FalcoNefasto 尚未对本改版作出授权、审核或背书。** 我已通过 N 网私信向作者发出授权请求。这不是官方发布；如果作者反对，本仓库会下架。
>
> 原 Mod：**AOT3 VRAM Pool Fix**，作者 **FalcoNefasto**
> - Nexus Mods：https://www.nexusmods.com/attackontitan3/mods/84
> - GitHub：https://github.com/FalcoNefasto/aot3-vram-pool-fix
> - 许可：MIT，Copyright (c) 2026 FalcoNefasto — 全文见 [LICENSE](LICENSE)

这是给 **AOT3 VRAM Pool Fix v2.0.0** 做的社区 1.04 适配，适用于 Steam《进击的巨人3 / A.O.T. 3》**1.04**。提供两个界面版本，共用同一个 1.04 修复 DLL：**简体中文界面**版和**原版英文界面**版（工具未改动）。

## 改了什么

- **1.04 适配**：更新 build guard，重新定位 1.04 `AOT3.exe` 上 `PoolConfig`、`UploadBoundsGuard`、`StreamingFenceYield`、`UploadFenceWaitTiming` 等启用钩子的调用点、目标函数、vtable 槽和签名字节。
- **两个界面版本**：`zh-CN` 包里是简体中文的 `AOT3VRAMFix.exe`；`English` 包里是原版 v2.0.0 的英文 `AOT3VRAMFix.exe`，一字未改。两个版本的配置键名和下拉值（`Enabled`、`Mode`、`auto` 等）都保留英文——它们要读写 DLL 配置，翻译会写坏配置。
- 不修改 `AOT3.exe`，不动存档。
- 包内 `XINPUT1_4.dll` 使用原版 v2.0.0 的默认配置（`GpuVramGB=0`、`PoolMode=auto` 等）。

## 1.04 上验证到的情况

- `supported=1`；`PoolConfig`、`UploadBoundsGuard`、`StreamingFenceYield`、`UploadFenceWaitTiming` 钩子都安装，`LoaderPriorityBoost` / `Telemetry` 线程启动。
- `PoolConfig: ... limitUnits=160 mode=auto ...` → `selectedLimitUnits=128 (supported budget band -> cap)`。
- 已实际读档进游戏；日志有 `UploadBoundsGuard: first guarded copy count=16 bytes=448 capacity=448`。
- 中文版和原版英文版的 `AOT3VRAMFix.exe --selftest` 都通过。

**没有验证：** 完整任务流程、长时间稳定性、性能提升幅度；默认关闭的实验性选项没有在 1.04 上重新启用测试。只支持 Steam 1.04 的 `AOT3.exe`（大小 `69176312`，SHA-256 `3882B93AD5047DCB2BF3F2C74914D35EB77AB0E505CE7372E7F38D2C9E2C6BD3`）。

## 下载

两个压缩包，共用同一个 1.04 修复 `XINPUT1_4.dll` 和原版 v2.0.0 默认配置：

- **简体中文界面：** [`AOT3.VRAM.Pool.Fix.1.04.Community.Update.zh-CN.zip`](AOT3.VRAM.Pool.Fix.1.04.Community.Update.zh-CN.zip) — SHA-256 `827003AF01F2795B48E4EBA8D1D2FC5148AFFD205D11C67AADB9AF78C4E70874`
- **原版英文界面（未改动）：** [`AOT3.VRAM.Pool.Fix.1.04.Community.Update.English.zip`](AOT3.VRAM.Pool.Fix.1.04.Community.Update.English.zip) — SHA-256 `CCC89AA95CAA498DDAB5CC5BCBF91C8DCE3E2EBB8F2BA2F13D86ECB4C3888646`

每个包包含：`XINPUT1_4.dll`、`AOT3VRAMFix.exe`、`LICENSE.txt`、`README.md`。

| 文件 | SHA-256 |
|---|---|
| `XINPUT1_4.dll`（两个版本相同） | `590EF84B032A55571860D9B4CFB0B9B14B3EF3705BFDAE7F09018D0E9A6E5D47` |
| `AOT3VRAMFix.exe`（简体中文版） | `C1AC226FF36E132750FF325BD8B852F99A608D5F5128E426B9E1B5DF8BB21C4B` |
| `AOT3VRAMFix.exe`（原版英文版） | `39655F243362EA18BF4A1872437D5B597853350BBCB433A072107D5F83215FE2` |

## 安装方法

1. 先关闭游戏。
2. 若游戏目录里有旧的 `XINPUT1_4.dll` / `AOT3VRAMFix.exe`，先备份并移除。
3. 把 `XINPUT1_4.dll` 和 `AOT3VRAMFix.exe` 解压到 `AOT3.exe` 同目录（有 `asset\` 文件夹的那个目录）。
4. 运行 `AOT3VRAMFix.exe`：想参考推荐值就先在下拉框选择显卡显存，不确定就保持默认，然后保存——中文版点 **保存**，原版英文版点 **Save**。保存前确保游戏已关。
5. 正常启动游戏。看游戏目录的 `AOT3VRAMFix.log`，有 `supported=1` 和 `PoolConfig hook installed` 就是生效了。

**卸载**：删除游戏目录里的 `XINPUT1_4.dll`、`AOT3VRAMFix.exe`，可选删除 `AOT3VRAMFix.log`。

## 注意

- 只支持 1.04；1.03 请用原作者原版 v2.0.0。
- 不要和 Stutter Reduction 的 `dinput8.dll`、StreamingBudget 或其它 hook DLL 一起用。
- `AOT3VRAMFix.exe` 需要 .NET Framework 4.8（Win10/11 一般自带）。
- 默认关闭的实验性选项未在 1.04 上逐项验证，建议保持关闭。

## 致谢与许可

- 原作、代码、文档与调校：**FalcoNefasto** — https://github.com/FalcoNefasto/aot3-vram-pool-fix
- 1.04 适配与简体中文：`[Rinko17892553054]`（英文界面版使用 FalcoNefasto 的原版英文工具，未改动）
- MIT License — 见 [LICENSE](LICENSE)。保留了原作者版权声明与许可全文。

**这不是官方版本，未获得原作者 FalcoNefasto 的授权、审核或认可。**
