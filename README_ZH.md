![danusha Pearl Miner](https://danusha2345.github.io/danusha-pearl-miner/banner.jpg)

# danusha Pearl Miner 0.2.13

[Русский](README.md) · [English](README_EN.md) · **中文**

Pearl（PRL）挖矿软件，支持 V3 和 V4 FP8。适用于 Windows x64、Linux x64 和 HiveOS。开发者费率为 1%。

**下载** · [GitHub](https://github.com/danusha2345/danusha-pearl-miner/releases) · [GitLab](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases)

**0.2.13 更新** · 升级 NVIDIA Pearl V3/V4 内核并重新编译最新 AMD ROCm 7.0 HIP（`gfx1030..gfx950`，`max_GLIBC=2.7/2.2`）和 Intel Arc SYCL/XMX（`acm-g10/11/12, bmg, pvc`，`max_GLIBC=2.32`，CPU 一致性测试通过）后端：
- **Pearl V4：** 在 `v4_quantize_and_scan_fp8` 接入 `use_fast_replay`（RTX 3090 `1350/5001 +90`：`1,374.064` → **`1,395.668 ops/s`，`+1.57%`**，`v4_selftest=0`）；修复 `192×128` 内核中 `SM89/SM90` 缺失的 `h100_promote()`（`168r/0s`）；`sm_90a` WGMMA 增加 `ScaleD` 模板消除 `(C7514)`（`158r/0s`）。
- **Pearl V3（`tickets`）：** 跳过 `hash_block` 末轮多余消息置换（`6.611` → **`6.614 ops/s`，`+0.05%`**，`sig=(19,3070596099)` 完全一致）。

> `--reset-gpus` 必须指定 `-d ID` 或 `-d all`，并拒绝 `--dry-run`。

## 快速开始

完整解压安装包。将 `POOL_URL` 替换为包含协议和端口的矿池地址，将 `WALLET` 替换为你的 PRL 钱包地址。Windows 使用第一条命令，Linux 使用第二条。

```powershell
.\danusha_pearl_miner.exe -o POOL_URL -u WALLET -w rig01
```

```bash
./danusha-pearl-miner -o POOL_URL -u WALLET -w rig01
```

在 HiveOS 中选择 **Custom**，填写矿工名称 `danusha_pearl_miner`，粘贴发布页中 `*-hiveos.tar.gz` 的直接下载链接。钱包模板为 `%WAL%.%WORKER_NAME%`。

## 调优与实测

- 默认使用 `--algo auto`，根据矿池任务自动选择版本。也可用 `--algo v3` 或 `--algo v4` 手动指定。
- `--preset perf-watt` 将桌面版 RTX 5090 的核心频率设为 1800 MHz，显存频率和功耗上限保持不变。
- 使用 `--cclk`、`--mclk` 和 `--pl` 手动调整频率和功耗上限。`--find-undervolt` 可在负载下测试适合降压的核心频率偏移量。

Linux CUDA 12.8 离线 V4 4096³ 测试中，RTX 3090 在 1500/9501 MHz 下从 0.997 提升到 **1.487 TMAC/s**，能效提高 44%。RTX 4090 在 2100/10251 MHz 下从 2.164 提升到 **3.209 TMAC/s**，能效提高 9.3%。以上是测试版计算库与 0.2.10 的对比，需手动启用。

V4 开启 `DANUSHA_V4_SIMT_PAD=1` 时，`DANUSHA_V4_SIMT_GROUP` 取 0、4、8、16 时，N 必须分别为 32、128、256、512 的整数倍。组大小为 8 时，N=4096 有效，N=384 会报错。 [配置与实测](https://danusha2345.github.io/danusha-pearl-miner/#benchmarks)

[调优指南（英文）](TUNING_GUIDE_EN.md) · [计算器](https://danusha2345.github.io/danusha-pearl-miner/)

## 命令行参考

<details>
<summary>展开全部启动参数、别名和使用限制（0.2.12）</summary>

以下列出 84 个长选项和 8 个短选项，含别名。选项区分大小写，方括号表示可选值。在解压目录中运行程序，后接所需参数。HiveOS 的额外参数栏只填选项和参数值。

查看帮助和版本不会初始化 GPU，列出设备只会查询驱动程序。帮助中的 `danusha-launcher` 是启动器名称。请按操作系统选用以下命令，每次运行一条。

```powershell
.\danusha_pearl_miner.exe --help
.\danusha_pearl_miner.exe --version
.\danusha_pearl_miner.exe --list-devices
```

```bash
./danusha-pearl-miner --help
./danusha-pearl-miner --version
./danusha-pearl-miner --list-devices
```

### 设备、算法和矿池

| 选项 | 用法 |
|---|---|
| `-h`、`--help` | 显示帮助后退出。 |
| `-V`、`--version` | 显示版本后退出。短选项使用大写 V。 |
| `--list-devices` | 列出检测到的设备后退出。 |
| `-d`、`--devices`、`--device` | 按编号选择显卡，如 `-d 0,1` 或 `-d 0 1`。也可使用 PCI BDF 标识符或 `all`。 |
| `-a`、`--algo` | 默认 `auto`。V3 可用 `v3`、`pearl`、`pearl-v3`、`pearlv3`、`pearlhash`。V4 可用 `v4`、`pearl-v4`、`pearlv4`、`fp8`、`pearl-fp8`。 |
| `--backend` | `auto` 依次尝试 CUDA、HIP、XMX。也可指定 `cuda`、`hip` 或 `xmx`。 |
| `--cuda-backend` | 默认 `auto`。V4 在 Linux 和 HiveOS 下提供 `cu128`、`cu133`，Windows 版的 `cu135` 是为兼容性保留的 `cu128` 副本，两个名称均加载同一 CUDA 12.8 构建。 |
| `-o`、`--pool`、`--url` | 指定矿池连接地址。重复使用可添加备用矿池。 |
| `--pool-auto-ping` | 测试各矿池的 TCP 连接，根据结果选择可用矿池。 |
| `-u`、`--wallet`、`--user` | 指定收款钱包或矿池用户名。 |
| `-w`、`--worker` | 指定矿机名。 |
| `-p`、`--pass`、`--password` | 设置矿池密码或认证参数，默认为 `x`。 |
| `--agent`、`--proxy` | 前者设置 Stratum 客户端标识，后者指定 SOCKS5 代理。 |
| `--tls-insecure` | 放宽 TLS 证书校验，降低连接安全性。 |
| `--quiet-dev-fee` | 隐藏开发者费用时段的日志，费率仍为 1%。 |

启动器可能忽略未知选项。Windows 的 `start-pool.bat` 中的 `--difficulty` 不受启动器支持，无法设置矿池会话难度。请使用矿池支持的认证参数。

### 频率、电压和配置文件

支持逐卡设置的选项可用英文逗号分隔多个值，顺序与 `-d` 一致。单个值适用于所有选中的显卡。列表不足时，后续显卡沿用最后一个值。数值列表中的空项或 `-` 表示跳过该卡，已应用的设置保持不变。

| 选项 | 用法与限制 |
|---|---|
| `--preset` | 逐卡选择 `quiet`、`eco`、`balanced`、`max`、`safe-12v`（别名 `safe`）或 `perf-watt`。`perf-watt` 仅适用于桌面版 RTX 5090，在 V3 和 V4 下将核心频率设为 1800 MHz，显存频率、频率偏移、风扇和功耗上限不变。手动指定的 `--cclk` 优先。 |
| `--cclk`、`--mclk` | 分别锁定核心和显存频率，单位为 MHz，支持逐卡设置。 |
| `--coff`、`--moff` | 分别设置核心和显存频率偏移量，单位为 MHz，支持逐卡设置。 |
| `--pl` | 设置功耗上限，单位为 W，支持逐卡设置。 |
| `--lock-mclk` | 通过 `nvidia-smi` 统一锁定 NVIDIA 显卡的显存频率。只接受一个整数，单位为 MHz。 |
| `--force-low-mclk` | 解除 V4 的显存频率下限保护，允许将显存频率锁定在 1500 MHz 以下。 |
| `--vf-lock-mv` | 通过 Windows NVAPI 锁定电压频率曲线上的工作点，以 mV 指定电压。 |
| `--vcore-target` | 设置目标核心电压，须同时指定 `--cclk`。范围为 575–1150 mV，默认下限为 700 mV。 |
| `--override-voltage-cap` | 允许 `--vcore-target` 使用 575–699 mV。电压过低可能导致运行不稳定。 |
| `--fabric-clock-ratio`、`--xbar-ratio` | 通过 RMControl 设置 XBAR 频率比，须同时指定 `--cclk`。取值 `0.45` 至 `1.00`，V4 至少为 `0.75`。小数点使用英文句点。 |
| `--fabric-min-mv` | 设置 MSVDD 电压下限，范围为 575–1000 mV，需要 RMControl 支持。 |
| `--power-save` | 逐卡设置节能等级 0–3。效果取决于计算内核是否支持。 |
| `--profile`、`--save-profile` | 后接文件名，分别用于读取和保存 JSON 格式的显卡设置。加载时，命令行显式指定的值优先。 |
| `--find-undervolt`、`--uv-margin` | 在 NVIDIA CUDA 负载下逐步测试核心频率偏移量。从测得的上限中减去安全余量，默认余量为 30 MHz，可用第二个选项调整。若未指定 `--save-profile`，结果保存在程序目录下的 `danusha_oc_profile.json`。 |
| `--reset-gpus` | 恢复所选显卡的默认设置并退出。必须指定 `-d ID` 或 `-d all`。不支持预演。 |

调节频率、电压和风扇需要驱动支持及相应权限。

降压测试仅支持 NVIDIA CUDA。Linux 单卡示例为 `./danusha-pearl-miner --find-undervolt -d 0`。如需锁定频率，请提前单独设置。请勿将 `--cclk` 或 `--mclk` 与 `--find-undervolt` 一起使用。`--preset` 和 `--coff` 均不决定搜索范围。

测试不会更改风扇设置或频率锁定。测试结束后会恢复原始 P0 偏移量。若指定了 `--pl`，还会恢复原始功耗上限。测试中断、任一显卡确认失败或未能完全恢复原始设置时，均不会保存新配置。

### 散热、保护和系统设置

| 选项 | 用法与限制 |
|---|---|
| `--fan` | 逐卡设置固定风扇转速百分比（0–100）或 `auto`。 |
| `--fan-eco`、`--target-temp` | 启用自动调速并设置 GPU 目标温度。默认 52 °C，`quiet` 模式为 58 °C。 |
| `--fan-min`、`--fan-max` | 自动调速的下限和上限，默认分别为 30% 和 75%。`quiet` 模式的上限为 45%。 |
| `--max-temp` | GPU 达到指定温度时暂停，单位为 °C。默认值 0 表示关闭此功能。 |
| `--watchdog` [秒]、`--watchdog-timeout`、`--no-watchdog` | 监测程序是否卡死，默认超时为 45 秒。若 `--watchdog-timeout` 的值大于 0，则优先使用该值（秒）。使用 `--watchdog 0` 或 `--no-watchdog` 可关闭监测。 |
| `--yield-gpu` | 其他程序使用显卡时自动暂停挖矿。 |
| `--deep-eco`、`--pcie-gen` | 仅限 Linux 的 root 用户，会改变系统设置。前者调整 PCI 电源管理并解除 HDA 和 USB-C 设备的驱动绑定，后者将 PCIe 链路降至第 1 代或第 2 代，取值 `1` 或 `2`。 |
| `--amd-vo`、`--amd-sclk`、`--amd-mclk` | 在 Linux 下通过 AMD 驱动的 sysfs 接口设置电压偏移量（mV）、最高核心频率和最高显存频率（MHz）。 |
| `--amd-soc-floor` | 在 Linux 下运行 V3 时，将 AMD 显卡的 SoC 和 FCLK 固定在状态 0。 |

### 诊断、V4 和自动调优

除只读探测外，以下测试都会产生负载。离线测试 V4 时，在程序名后加上 `--algo v4 --v4-test --no-update-check`，不要指定矿池。连接矿池后，即使指定 `--v4-test` 也可能进入挖矿模式。

| 选项 | 用法与限制 |
|---|---|
| `--nvrm-probe` | 通过 RMControl 以只读方式检查 XBAR 和 MSVDD 是否可用，然后退出。 |
| `--gpu-test` [模式]、`--mem-test` [模式] | 分别测试 GPU 计算和显存。可选 `quick`（默认）或 `full`。 |
| `--hip-selftest`、`--hip-bench` | 分别运行 AMD HIP 自检和性能测试。 |
| `--xmx-selftest`、`--xmx-bench` | 分别运行 Intel XMX 自检和性能测试。 |
| `--v4-test` | 未指定矿池时运行 V4 离线自检和性能测试。 |
| `--v4-m`、`--v4-n`、`--v4-k` | 设置 V4 矩阵的三个维度，默认均为 1024。 |
| `--v4-batches` | 指定批次数。测试时默认为 5，连接矿池时 0 表示持续运行。 |
| `--v4-nbits` | 以十六进制指定测试难度，默认为 `0x1e0fffff`。 |
| `--tune`、`--retune` | 自动选择 V4 计算内核。`--retune` 跳过缓存重新测试，与 `--eff-tune` 一起使用时也会重新进行能效调优。 |
| `--eff-tune` [百分比] | 连接矿池后在线优化 CUDA 能效。允许的算力降幅为 0–50%，默认 3%。 |
| `--kwh-price`、`--coin-rev` | 供 `--eff-tune` 使用，分别表示每千瓦时电费和每天每 TH/s 的收入，均以美元计。 |

HIP 和 XMX 需要 Linux 安装包中的相应库。`--algo v4` 只指定算法版本，实际使用的计算内核以日志为准。0.2.12 在 RTX 4090 上默认使用精确的 SIMT 实现，早期原生 FP8 的测试数据不适用于此路径。

### 监控、通知和更新

| 选项 | 用法 |
|---|---|
| `--api-port` | 设置本地 HTTP API 和网页界面的端口。默认关闭，HiveOS 脚本会填入 4067。 |
| `--api-control` | 允许通过本地 API 发送控制请求。单独使用不会开启端口。 |
| `--oc-live` | 允许通过网页实时调整显卡参数，同时启用 API 控制。未指定端口时使用 4067。 |
| `--alert-webhook` | 指定接收告警的 Webhook 地址。 |
| `--alert-drop-pct`、`--alert-temp`、`--alert-cooldown` | 分别设置算力下降阈值、温度阈值和同类告警的最短间隔，默认值为 20%、85 °C 和 300 秒。 |
| `--update`、`--self-update` | 从 GitHub 下载更新，核对 SHA-256 后安装。 |
| `--no-update-check` | 关闭启动时的后台更新检查。 |

</details>
