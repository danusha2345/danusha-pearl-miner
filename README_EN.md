![danusha Pearl Miner](https://danusha2345.github.io/danusha-pearl-miner/banner.jpg)

# danusha Pearl Miner 0.2.10

[Русский](README.md) · **English** · [中文](README_ZH.md)

Pearl (PRL) miner for V3 and V4 FP8. Windows and Linux x64, HiveOS. Developer fee 1%.

**Download** · [GitHub](https://github.com/danusha2345/danusha-pearl-miner/releases) · [GitLab](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases)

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

At a 1650 MHz core clock on an RTX 5090, lowering memory from 13,801 to 810 MHz cut V3 board power from 238 to 226 W at 275 TH/s. In the V4 FP8 test, 7001 MHz memory improved efficiency by 3.8–4.2%. Both tests ran offline.

[Tuning guide](TUNING_GUIDE_EN.md) · [Calculator](https://danusha2345.github.io/danusha-pearl-miner/)
