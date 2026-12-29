# AOT3 VRAM Pool Fix — 1.04 Community Update (Simplified Chinese + English UI)

> **Unofficial community update — not endorsed by the original author.**
>
> **Permission from the original author (FalcoNefasto) has not been received as of 2026-12-29.** I sent a permission request through a Nexus Mods private message. This is not an official release; the original author has not reviewed or approved it. If the author objects, this repository will be taken down.
>
> Original mod: **AOT3 VRAM Pool Fix** by **FalcoNefasto**
> - Nexus Mods: https://www.nexusmods.com/attackontitan3/mods/84
> - GitHub: https://github.com/FalcoNefasto/aot3-vram-pool-fix
> - License: MIT, Copyright (c) 2026 FalcoNefasto — full text in [LICENSE](LICENSE)

Community compatibility update for **AOT3 VRAM Pool Fix v2.0.0** on the Steam **1.04** build of Attack on Titan 3 / A.O.T. 3. Two UI editions are provided, both using the same 1.04-compatible DLL: a **Simplified Chinese** config GUI and the **original English** config GUI (untouched).

![Simplified Chinese Pool VRAM tab](screenshots/01-pool.png)

## What changed

- **1.04 compatibility:** updated the build guard and remapped the hook call sites, targets, vtable slots and signature constants for the 1.04 `AOT3.exe`.
- **Two GUI editions:** the `zh-CN` package contains the Simplified Chinese `AOT3VRAMFix.exe`; the `English` package contains the original v2.0.0 English `AOT3VRAMFix.exe`, unmodified. Config keys and values (`Enabled`, `Mode`, `auto`, `PoolLimitUnits`, etc.) stay in English in both because they are read from and written to the DLL config block.
- **No game EXE or save files are modified.** Everything still runs through the `XINPUT1_4.dll` proxy.
- The bundled `XINPUT1_4.dll` uses the original v2.0.0 default configuration (`GpuVramGB=0`, `PoolMode=auto`, etc.).

## Verified on Steam 1.04

- `supported=1`; `PoolConfig`, `UploadBoundsGuard`, `StreamingFenceYield` and `UploadFenceWaitTiming` hooks installed; `LoaderPriorityBoost` and `Telemetry` started.
- `PoolConfig: ... limitUnits=160 mode=auto ...` → `selectedLimitUnits=128 (supported budget band -> cap)`.
- A save was loaded into gameplay; the log shows `UploadBoundsGuard: first guarded copy count=16 bytes=448 capacity=448`.
- `AOT3VRAMFix.exe --selftest` passes for both the Chinese edition and the original English edition.

**Not verified:** full mission playthrough or long-session stability; optional experimental features that are off by default were not re-enabled/retested on 1.04. No performance improvement is claimed. This build is for the Steam 1.04 `AOT3.exe` only (`69176312` bytes, SHA-256 `3882B93AD5047DCB2BF3F2C74914D35EB77AB0E505CE7372E7F38D2C9E2C6BD3`); other versions are rejected by the build guard.

## Download

Two archives, both with the same 1.04-compatible `XINPUT1_4.dll` and original v2.0.0 default config:

- **Simplified Chinese UI:** [`AOT3.VRAM.Pool.Fix.1.04.Community.Update.zh-CN.zip`](AOT3.VRAM.Pool.Fix.1.04.Community.Update.zh-CN.zip) — SHA-256 `827003AF01F2795B48E4EBA8D1D2FC5148AFFD205D11C67AADB9AF78C4E70874`
- **Original English UI (untouched):** [`AOT3.VRAM.Pool.Fix.1.04.Community.Update.English.zip`](AOT3.VRAM.Pool.Fix.1.04.Community.Update.English.zip) — SHA-256 `CCC89AA95CAA498DDAB5CC5BCBF91C8DCE3E2EBB8F2BA2F13D86ECB4C3888646`

Each archive contains `XINPUT1_4.dll`, `AOT3VRAMFix.exe`, `LICENSE.txt`, and `README.md`.

| File | SHA-256 |
|---|---|
| `XINPUT1_4.dll` (both editions) | `590EF84B032A55571860D9B4CFB0B9B14B3EF3705BFDAE7F09018D0E9A6E5D47` |
| `AOT3VRAMFix.exe` (zh-CN edition) | `C1AC226FF36E132750FF325BD8B852F99A608D5F5128E426B9E1B5DF8BB21C4B` |
| `AOT3VRAMFix.exe` (English edition, original) | `39655F243362EA18BF4A1872437D5B597853350BBCB433A072107D5F83215FE2` |

## Installation

1. Close the game.
2. Back up and remove any older `XINPUT1_4.dll` / `AOT3VRAMFix.exe` in the game folder.
3. Extract `XINPUT1_4.dll` and `AOT3VRAMFix.exe` next to `AOT3.exe`.
4. Run `AOT3VRAMFix.exe`, choose your GPU VRAM if you want a recommendation, keep the defaults if unsure, and save — click **保存** in the Chinese edition or **Save** in the English edition. Close the game before saving.
5. Launch the game. `AOT3VRAMFix.log` should show `supported=1` and `PoolConfig hook installed`.

**Uninstall:** delete `XINPUT1_4.dll`, `AOT3VRAMFix.exe` and optionally `AOT3VRAMFix.log` from the game folder.

## Requirements / notes

- Windows x64; Steam version 1.04 only. For 1.03 use the original v2.0.0.
- `.NET Framework 4.8` for `AOT3VRAMFix.exe` (included in Windows 10/11).
- Do not combine with other hook mods (Stutter Reduction `dinput8.dll`, StreamingBudget plugins, etc.).
- Keep experimental options off; they were not retested on 1.04.

## Credits and license

Original mod, code, documentation and tuning: **FalcoNefasto** — https://github.com/FalcoNefasto/aot3-vram-pool-fix

1.04 compatibility update and Simplified Chinese localization: `[Rinko17892553054]` (the English edition uses FalcoNefasto's original English GUI unchanged)

MIT License — see [LICENSE](LICENSE). Full original copyright notice and permission text are included. This is an unofficial community update; permission from the original author has not been received.

中文说明见 [README.zh-CN.md](README.zh-CN.md)。
