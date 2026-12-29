# danusha Pearl Miner 0.2.13 · GPU tuning

[Русский](TUNING_GUIDE.md) · **English** · [All options in the README](README_EN.md) · [Calculator](https://danusha2345.github.io/danusha-pearl-miner/)

## Record a baseline

Extract the entire archive. Use `.\danusha_pearl_miner.exe` on Windows or `./danusha-pearl-miner` on Linux. Append the arguments below to the executable name.

1. Check the release with `--version` and the GPU indices with `--list-devices`. Use `--help` for a short reference.
2. Select an idle GPU with `-d 0`, substituting its index. After warm-up, record the algorithm, actual core and memory clocks, power limit, temperature, throughput and mean board power.
3. Change one setting at a time. Repeat the baseline and the new profile with the same job and duration. Check actual clocks, errors and rejected results.
4. Calculate efficiency by dividing throughput by mean power over the same interval. Compare V3 and V4 separately. Board power differs from total system power at the wall.

## Offline checks

These tests put load on the GPU. Run one at a time without pool settings or other jobs on the selected device.

| Arguments | Check |
|---|---|
| `-d 0 --gpu-test quick --no-update-check` | Short compute test. Replace `quick` with `full` for an extended run. |
| `-d 0 --mem-test quick --no-update-check` | VRAM test. Also accepts `full`. |
| `-d 0 --algo v4 --v4-test --no-update-check` | V4 self-test and benchmark. Defaults to 1024 × 1024 × 1024 and five batches. |

For V4, record `--v4-m`, `--v4-n`, `--v4-k` and `--v4-batches` with the result. Runs at 1024³ and 4096³ are not directly comparable. Check the selected kernel, self-test and proof count. A `16/16 PASS` line confirms only the 16 sampled proofs. Offline throughput does not establish how many results a pool accepts.

## Profiles and manual controls

| Goal | Options |
|---|---|
| Select a built-in profile | `--preset quiet`, `eco`, `balanced` or `max`. Settings vary by model. `safe-12v` and `safe` use `eco` with a model-specific power cap. |
| Change only the desktop RTX 5090 core | `--preset perf-watt` sets 1800 MHz for V3 and V4, leaving memory, offsets, fan and power limit alone. Explicit `--cclk` takes priority. |
| Set clocks and offsets | `--cclk` and `--mclk` lock clocks. `--coff` and `--moff` set offsets. All use MHz. `--pl` takes watts. |
| Control cooling | `--fan-eco` adjusts fan speed toward `--target-temp` between `--fan-min` and `--fan-max`. `--fan` accepts a fixed percentage or `auto`. `--max-temp` sets a separate pause threshold. |
| Reuse settings | `--save-profile rig.json` saves settings. `--profile rig.json` loads them. Explicit command-line values take priority. |
| Restore stock settings | The rebuilt 0.2.12 requires `-d ID` or `-d all` for `--reset-gpus` and rejects `--dry-run`. The original 0.2.12 archive ignored `--dry-run` and could reset all GPUs. Never use it to preview a reset. Stop other GPU control tools first. |

Per-GPU lists follow the order in `-d`. In `-d 2,0 --preset quiet,balanced`, GPU 2 gets the first profile. In numeric lists an empty field or `-` omits an explicit value, so a profile default may still apply. A short list repeats the last element.

## V3 and V4 differences

- **V3 CUDA.** If the CPU is busy, compare the default run with the environment variable `DANUSHA_SYNC_MODE=block`. This switches to blocking waits for GPU completion. Measure CPU time and throughput on the same job. Unset the variable and restart to restore the default.
- **V4.** By default the guard skips or releases memory locks below **1500 MHz**, including when `--algo auto` switches from V3. `--force-low-mclk` disables this guard. The software threshold does not determine the most efficient clock.
- **Kernel choice.** In 0.2.12, RTX 3090 and 4090 use exact SIMT for V4 by default. RTX 50 series uses native FP8. Use `--tune` to benchmark V4 kernels or `--retune` to repeat the search.
- **Efficiency.** `--eff-tune` operates during CUDA pool mining. Its value is the allowed percentage drop in speed. `--kwh-price` and `--coin-rev` supply electricity cost and revenue.

### Optional V4 profiles for the RTX 3090 and 4090

For a single card on Linux, run these commands in the same shell before starting the miner. Select `--algo v4 --cuda-backend cu128`. Use a separate process for other GPU models.

```bash
export DANUSHA_V4_VARIANT=0 DANUSHA_V4_BATCH_STACK=4
export DANUSHA_V4_SIMT_PAD=1 DANUSHA_V4_SIMT_PIPE=1
export DANUSHA_V4_SIMT_GROUP=8  # RTX 3090
# export DANUSHA_V4_SIMT_GROUP=0  # RTX 4090
export DANUSHA_V4_TRACE_PATH=1
```

For the 4090, use group 0 instead of 8. Check for `stride=144 parity=65536` and `pipe=1` in the log.

In the V4 profile with `DANUSHA_V4_SIMT_PAD=1`, N must be divisible by 32, 128, 256 or 512 for `DANUSHA_V4_SIMT_GROUP` values 0, 4, 8 or 16 respectively. Group 8 accepts N=4096 and rejects N=384. On Windows, `cu135` is a compatibility copy of `cu128`. Both names load the same CUDA 12.8 build.

Do not enable this on RTX 50 series. Remove the six variables and restart to restore automatic selection. Results were measured with pre-release libraries at 4096³. Memory at 810 MHz slowed the RTX 3090 sharply. [Measurements](https://danusha2345.github.io/danusha-pearl-miner/#benchmarks)

## Undervolting and limits

Undervolt scanning requires NVIDIA CUDA. For one GPU on Linux, run `./danusha-pearl-miner --find-undervolt -d 0`. Set any fixed clocks separately beforehand. Do not pass `--cclk` or `--mclk` with `--find-undervolt`. Neither `--preset` nor `--coff` sets the search range.

The scan leaves fans and clock locks unchanged. It restores the original P0 offsets and, if `--pl` was specified, the original power limit. An interruption, a failed confirmation on any GPU or an incomplete restore prevents saving a new profile.

`--uv-margin` subtracts 30 MHz by default. Back up the old profile and check stability on the intended algorithm.

`--vf-lock-mv` requires Windows NVAPI. Both `--vcore-target` and `--fabric-clock-ratio` require `--cclk`. Use `--nvrm-probe` to check XBAR and MSVDD support. Available controls depend on the GPU, driver and permissions. See the [command reference](README_EN.md) for ranges and limits.

## HiveOS

Select **Custom**. Enter `danusha_pearl_miner`, the direct link to the `*-hiveos.tar.gz` asset from [GitHub](https://github.com/danusha2345/danusha-pearl-miner/releases) or [GitLab](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases), the template `%WAL%.%WORKER_NAME%` and your pool details. Enter only options in the extra arguments field. Leave it blank for automatic algorithm selection. Local statistics default to port 4067.
