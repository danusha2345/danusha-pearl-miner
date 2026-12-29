![danusha Pearl Miner](https://danusha2345.github.io/danusha-pearl-miner/banner.jpg)

# danusha Pearl Miner 0.2.13

[Русский](README.md) · **English** · [中文](README_ZH.md)

Pearl (PRL) miner for V3 and V4 FP8. Windows and Linux x64, HiveOS. Developer fee 1%.

**Download** · [GitHub](https://github.com/danusha2345/danusha-pearl-miner/releases) · [GitLab](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases)

**New in 0.2.13** · Updated NVIDIA Pearl V3/V4 kernels and rebuilt AMD ROCm 7.0 HIP (`gfx1030..gfx950`, `max_GLIBC=2.7/2.2`) and Intel Arc SYCL/XMX (`acm-g10/11/12, bmg, pvc`, `max_GLIBC=2.32`, CPU parity PASS) backends:
- **Pearl V4:** wired `use_fast_replay` in `v4_quantize_and_scan_fp8` (`1,374.064` → **`1,395.668 ops/s`, `+1.57%`** on RTX 3090 `1350/5001 +90`, `v4_selftest=0`); fixed missing `h100_promote()` for `SM89/SM90` 14-bit accumulators in `192×128` (`168r/0s`); added `ScaleD` template to Hopper `sm_90a` WGMMA eliminating `(C7514)` (`158r/0s`).
- **Pearl V3 (`tickets`):** skipped redundant final-round message permutation in `hash_block` (`6.611` → **`6.614 ops/s`, `+0.05%`**, parity `sig=(19,3070596099)`).

> `--reset-gpus` requires `-d ID` or `-d all` and rejects `--dry-run`.

## Quick start

Extract the entire archive. Replace `POOL_URL` with the pool URL including scheme and port, and `WALLET` with your PRL address. Use the first command on Windows and the second on Linux.

```powershell
.\danusha_pearl_miner.exe -o POOL_URL -u WALLET -w rig01
```

```bash
./danusha-pearl-miner -o POOL_URL -u WALLET -w rig01
```

In HiveOS select **Custom**, enter `danusha_pearl_miner` and paste the direct link to the `*-hiveos.tar.gz` release asset. Use `%WAL%.%WORKER_NAME%` as the wallet template.

## Tuning and results

- `--algo auto` follows the pool job. To select a version manually, use `--algo v3` or `--algo v4`.
- `--preset perf-watt` sets the desktop RTX 5090 core to 1800 MHz and leaves memory and power limits unchanged.
- Use `--cclk`, `--mclk` and `--pl` for manual tuning or `--find-undervolt` for undervolting.

In an offline V4 4096³ test on Linux with CUDA 12.8, the RTX 3090 at 1500/9501 MHz reached **1.487 vs 0.997 TMAC/s** (+44% efficiency). The RTX 4090 at 2100/10251 MHz reached **3.209 vs 2.164 TMAC/s** (+9.3% efficiency). These were pre-release libraries compared with 0.2.10. Both profiles are opt-in.

In the V4 profile with `DANUSHA_V4_SIMT_PAD=1`, N must be divisible by 32, 128, 256 or 512 for `DANUSHA_V4_SIMT_GROUP` values 0, 4, 8 or 16 respectively. Group 8 accepts N=4096 and rejects N=384. [Profiles and results](https://danusha2345.github.io/danusha-pearl-miner/#benchmarks)

<details>
<summary><strong>All command-line options and limits · clocks, profiles, diagnostics and API</strong></summary>

The tables list 84 long and 8 short option names, including aliases. Square brackets mark optional values. Software ranges may be further limited by the GPU, driver or permissions.

### Check the installation offline

Run one command at a time in the extracted folder. Help and version do not initialize the GPU. Listing devices queries the drivers without a compute test.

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

In HiveOS, enter only the options and values in the extra arguments field. The usage line says `danusha-launcher`. Use the filenames shown above.

### Devices and connections

| Options | Purpose |
|---|---|
| `-h`, `--help` · `-V`, `--version` | Print help or version and exit. Names are case-sensitive. |
| `--list-devices` | List detected GPUs and exit. |
| `-d`, `--devices`, `--device` | Select GPUs by index, e.g. `-d 0,1` or `-d 0 1`, by PCI BDF or with `all`. |
| `-a`, `--algo` | Defaults to `auto`. V3 accepts `v3`, `pearl`, `pearl-v3`, `pearlv3`, `pearlhash`. V4 accepts `v4`, `pearl-v4`, `pearlv4`, `fp8`, `pearl-fp8`. |
| `--backend` | `auto` tries CUDA, HIP and XMX in order. Select `cuda`, `hip` or `xmx` explicitly if needed. |
| `--cuda-backend` | `auto`, `cu128`, `cu133` or `cu135`. See package limits below. |
| `-o`, `--pool`, `--url` | Pool connection string. Repeat for failover. |
| `--pool-auto-ping` | Select a pool by TCP latency. |
| `-u`, `--wallet`, `--user` · `-w`, `--worker` | Wallet or login, and worker name, respectively. |
| `-p`, `--pass`, `--password` | Pool password or authorization parameters. Default `x`. |
| `--agent` · `--proxy` | Stratum client identifier and SOCKS5 proxy, respectively. |
| `--tls-insecure` | Relaxes TLS certificate verification. |
| `--quiet-dev-fee` | Hide fee-cycle messages. The 1% fee still applies. |

### Clocks, voltage and profiles

CSV means comma-separated values in `-d` order. A single value applies to all selected GPUs. In numeric lists an empty field or `-` skips a position. A short list repeats its final value. Skipping a field does not reset a previous setting.

| Options | Purpose and limits |
|---|---|
| `--preset` | Per-GPU profile, CSV. `quiet`, `eco`, `balanced`, `max`, `safe-12v` (alias `safe`, eco with a model-specific power cap). `perf-watt` sets only the core to 1800 MHz for V3/V4 on a desktop RTX 5090. Explicit `--cclk` takes priority. |
| `--cclk`, `--mclk` | Lock core and memory clocks in MHz, CSV. |
| `--coff`, `--moff` | Core and memory clock offsets in MHz, CSV. |
| `--pl` | Power limit in watts, CSV. |
| `--lock-mclk` | Separate NVIDIA memory clock lock via `nvidia-smi`. Takes one integer in MHz. |
| `--force-low-mclk` | Override the V4 guard against memory locks below **1500 MHz**. The guard also applies when `auto` switches from V3 to V4. |
| `--vf-lock-mv` | Lock a voltage/frequency curve point in mV via Windows NVAPI. |
| `--vcore-target` | Core voltage target in mV. Requires `--cclk`. Range 575–1150 with a default floor of 700. |
| `--override-voltage-cap` | Remove the 700 mV floor for `--vcore-target`. Permits 575–699 mV, which can cause instability. |
| `--fabric-clock-ratio`, `--xbar-ratio` | RMControl XBAR clock ratio, 0.45–1.00. Requires `--cclk`. V4 minimum 0.75. |
| `--fabric-min-mv` | MSVDD voltage floor in mV, 575–1000. Requires RMControl support. |
| `--power-save` | Power-saving level 0–3, CSV. Effect depends on kernel support. |
| `--profile FILE` · `--save-profile FILE` | Load or save GPU settings in JSON. Explicit command-line values take priority when loading. |
| `--find-undervolt` · `--uv-margin MHz` | Test core offsets under load on NVIDIA CUDA. The margin defaults to 30 MHz below the highest passing offset. Without `--save-profile`, the output is `danusha_oc_profile.json` beside the executable. |
| `--reset-gpus` | Restore stock settings and exit. Requires `-d ID` or `-d all`. No preview mode. |

### Fans, protection and system settings

| Options | Purpose |
|---|---|
| `--fan` | Fixed fan percentage 0–100 or `auto`, CSV. |
| `--fan-eco`, `--target-temp` | Automatic fan control and GPU temperature target in °C. Default 52, or 58 for `quiet`. |
| `--fan-min`, `--fan-max` | Minimum and maximum automatic fan percentages. Defaults 30 and 75, with a 45% ceiling for `quiet`. |
| `--max-temp` | Pause at this GPU temperature in °C. Default 0 disables the guard. |
| `--watchdog [SEC]`, `--watchdog-timeout SEC`, `--no-watchdog` | Detect hangs, default 45 s. A positive timeout override takes precedence. Set `--watchdog 0` or use `--no-watchdog` to disable. |
| `--yield-gpu` | Pause automatically when another application uses the GPU. |
| `--deep-eco`, `--pcie-gen` | Linux root only. The first changes PCI power management and HDA/USB-C binding. The second selects PCIe generation 1 or 2. Both affect system settings. |
| `--amd-vo`, `--amd-sclk`, `--amd-mclk` | AMD Linux sysfs voltage offset in mV and maximum core and memory clocks in MHz. |
| `--amd-soc-floor` | AMD Linux, pin SoC and FCLK states to 0 in V3. |

### Tests, V4 and tuning

`--nvrm-probe` reads driver settings. Run load tests only on idle GPUs. To test V4 offline use `--algo v4 --v4-test --no-update-check` without pool options.

| Options | Purpose |
|---|---|
| `--nvrm-probe` | Check RMControl support for XBAR and MSVDD in read-only mode and exit. |
| `--gpu-test [MODE]`, `--mem-test [MODE]` | Separate compute and VRAM tests. Modes are `quick` (default) and `full`. |
| `--hip-selftest`, `--hip-bench` | AMD HIP self-test and benchmark. |
| `--xmx-selftest`, `--xmx-bench` | Intel XMX self-test and benchmark. |
| `--v4-test` | Select the V4 offline test when no pool is configured. |
| `--v4-m`, `--v4-n`, `--v4-k` | Matrix dimensions, each 1024 by default. |
| `--v4-batches` | Batch count. Defaults to 5 in a benchmark and 0 for continuous pool operation. |
| `--v4-nbits` | Hexadecimal benchmark difficulty, default `0x1e0fffff`. |
| `--tune`, `--retune` | Benchmark V4 kernels. The second bypasses cached results and also refreshes efficiency tuning when combined with `--eff-tune`. |
| `--eff-tune [PERCENT]` | Tune CUDA efficiency during pool mining. Allowed speed loss 0–50%, default 3%. |
| `--kwh-price`, `--coin-rev` | Electricity cost in USD per kWh and daily revenue in USD per TH/s for `--eff-tune`. |

### Monitoring and updates

| Options | Purpose |
|---|---|
| `--api-port` | Local HTTP API and web interface port. Off by default. HiveOS supplies 4067. |
| `--api-control` | Allow control requests to the local API. Requires an enabled API port. |
| `--oc-live` | Adjust GPU settings through the web interface. Enables API control and defaults to port 4067 if omitted. |
| `--alert-webhook` | Destination URL for Discord, Telegram or JSON notifications. |
| `--alert-drop-pct`, `--alert-temp`, `--alert-cooldown` | Alert thresholds and interval. Defaults are a 20% speed drop, 85 °C and 300 s between alerts. |
| `--update`, `--self-update` | Download, verify SHA-256 and install an update from GitHub. |
| `--no-update-check` | Disable the background update check. |

### Limits in 0.2.12

- `DANUSHA_SYNC_MODE=block` is a V3 CUDA environment variable. It switches from spinning to blocking while waiting for the GPU. Compare CPU use and throughput on the same job. Unset the variable and restart to restore the default.
- The launcher has no `difficulty` option for pool sessions. Unknown flags may be silently ignored. Use the authorization parameters supported by your pool.
- With pool settings present, `--v4-test` does not guarantee offline operation. `--algo v4` selects the algorithm without guaranteeing a specific kernel. RTX 3090 and 4090 default to exact SIMT. RTX 50 series uses native FP8. Compare runs at identical matrix dimensions.
- Linux and HiveOS include V4 CUDA libraries `cu128` and `cu133`. On Windows, `cu135` is a compatibility copy of `cu128`. Both names load the same CUDA 12.8 build. HIP and XMX require the corresponding Linux libraries. Check the actual selection in the log.
- Undervolt scanning requires NVIDIA CUDA. For one GPU on Linux, run `./danusha-pearl-miner --find-undervolt -d 0`. Set any fixed clocks separately beforehand. Do not pass `--cclk` or `--mclk` with `--find-undervolt`. Neither `--preset` nor `--coff` sets the search range.
- The scan leaves fans and clock locks unchanged. It restores the original P0 offsets and, if `--pl` was specified, the original power limit. An interruption, a failed confirmation on any GPU or an incomplete restore prevents saving a new profile.

</details>

[Tuning guide](TUNING_GUIDE_EN.md) · [Calculator](https://danusha2345.github.io/danusha-pearl-miner/)
