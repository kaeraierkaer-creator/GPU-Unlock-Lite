# GPU-Unlock Lite

这块 CMP 40HX 在 Windows 里解锁用的：算力（SS0/SS1）、光追 TTU、PCIe Gen2，点一下就完事，不用 U 盘、不进 EFI、也不用开测试签名。

原版 GPU-Unlock 太大、路线也绕，就把这次真正跑通的那套流程单独扒出来，配了个小窗口。这是 V1。

## 实测环境

- 主板 ZX-X99 D3 V1.31，Xeon E5 v3
- CMP 40HX（10DE:1F0B，TU106），驱动 616.92（32.0.16.1692）
- Windows 11 26300 系
- BIOS：Above 4G Decoding 开、ReBAR 开、CSM/Secure Boot 关
- GSP 固件模式 EnableGpuFirmware=1

**621.72（32.0.16.2172）实测过：不通过。** 3-gate 载荷在它的 booter（621.73.06）上不生效——SS0 还是 0、gate 没开。要适配 621 得重新做注入，没做。其他主板没试过。

## 用法

1. 双击 `GPU-Unlock-Lite-V1.exe`（会弹 UAC，点是）。首次运行会把自己的运行包解到 `%LOCALAPPDATA%\GPU-Unlock-Lite\V1\`。命令行版是另一个 zip：解压后双击 `一键解锁.bat`。
2. 点「一键解锁」，等一两分钟
3. 看到日志里 `gen2Ok=True` 就是成了；再点「检查状态」能看四项：

```
算力:  SS0=0x88888888  SS1=0x00000008   [已解锁]
光追:  TTU(0x21168)=0x00000001   [开]
链路:  PCIe 链路  Gen2 (5.0 GT/s) ×16
设备:  OK
```

**每次重启/断电后状态就没了，要重新点一次。** 这是 fuse 影子（易失寄存器），EFI 路线也一样。

## 流程（也是 unlock_all.ps1 干的事）

```
1. run_gate.ps1         3-gate 载荷单发 → 打开 PLM gate，顺带 SS0/SS1
2. full_exec_fast.ps1   DEBUGCTRL|=0x20 → FUSE_CTRL=3 (SENSE) → 等 idle
                        → EN_SW_OVERRIDE=1
                        → 写回被 SENSE 改掉的 3 个影子: 0x21324=4, 0x21410=1, 0x21434=1
                        → 清 0x21250/0x2157c/0x21580、TTU 0x21168=1、7 个 speed select=0
                        → policy: 0x8841c=0x60b4ad00, 0x8e110=1, 0x8e120=0,
                          0x8c2c0 清 bit2/3, 0x8c040 / 0x8c1c0 设 0b11
3. recover2.ps1          还原 stock 固件 + 重启设备
4. TLS 重试循环           pnputil 重载 → 等 3s → check --deep 看目标速率是不是 TLS=2
                        不是就再来一遍（最多 8 次）；整段最多 3 轮
5. pcie-gen2-win         写 Gen2 策略 + 根端口 Retrain 脉冲 → 链路 Gen2
6. check --deep          确认
```

第 1 步用的是改过的 `GPU-Unlock_v0.3.10_3gate_win.exe`（内嵌 3-gate 载荷，由 v0.3.7 基底 + 我们替换的 gz 载荷构成）+ `assets_mod`。
第 2 步是照 cmpunlocker v3.1.5 的 `gen3.rs` 来的：`DEBUGCTRL|=0x20` → `FUSE_CTRL=3`（SENSE）→ 清 `DISABLE_SW_OVERRIDE` → `EN_SW_OVERRIDE=1` → 写影子。
第 4/5 步是原版 GPU-Unlock 的 `pcie-gen2-win` 路线（`assets_std`）。

## 目录

- `src/` — 窗口程序（C# WinForms，单文件），`csc` 编译：
  `csc /target:winexe /win32icon:icon32.ico /win32manifest:app.manifest /r:System.Windows.Forms.dll /r:System.Drawing.dll GPU-Unlock-Lite.cs`
- `scripts/` — 解锁用的 PowerShell 脚本（`unlock_all.ps1` 是入口）
- 运行时依赖（**不在本仓库里**）：
  - `GPU-Unlock_v0.3.10_3gate_win.exe`、`GPU-Unlock_v0.4.2_win.exe`（GPU-Unlock 的改版 exe）
  - `assets_mod`、`assets_std`（GPU-Unlock 的资源目录：方案 JSON + 驱动文件）
  - 路径写死在脚本里（`$dir` / `$w`），换机器/换目录要改。

## 踩过的坑

- **Code 43**：单发之后如果没做“还原 stock 固件 + 重启设备”，设备会停在 43。
  还原（`route restore compute-w2file`）+ `pnputil /restart-device` 一般能回来；不行就重启；再不行断电（拔电源 30 秒）。
  偶尔需要「卸载设备节点 → 扫描硬件改动」再重启，设备名会从 `RTX 5090` 变回 `CMP 40HX`。
- **别在 GPU-Unlock 界面点“安装”**：它会注册一个登录任务 `GPU-Unlock PCIe Gen3 Bring-up`，开机后自动跑一条老流程（v0.6.x，会在 TLS 那步失败）→ 设备又 43。这个任务我删过两次。要开机自动解锁的话，应该让它跑 `unlock_all.ps1`。
- `XVE_LINK_CAP`（0x88084）低 4 位有时是 1 有时是 3 —— cap 是 1 的时候 TLS 写 2 不锁存，得靠 PnP 重载把 TLS 顶成 2 再拉 Gen2。
- TLS 重试最后发现是“**时间**”问题：step3 之后约 85~95 秒 TLS 才肯变 2，sleep 8s 和 3s 都一样。别指望把 sleep 再压小多少。

## 来源

- Cyridd/cmpunlocker v3.1.5 的 `windows/efi-rust/core/src/gen3.rs`（FUSE SENSE / EN_SW_OVERRIDE / TTU / policy 的顺序抄的这里，4-gate 那个版本还多了 SM 解锁 —— 没做进 Windows 流程）
- GPU-Unlock 工具（`pcie-gen2-win` 路线、`routes`/assets 机制）
