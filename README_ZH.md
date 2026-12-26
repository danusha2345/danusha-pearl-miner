![danusha Pearl Miner](https://danusha2345.github.io/danusha-pearl-miner/banner.jpg)

# danusha Pearl Miner 0.2.10

[Русский](README.md) · [English](README_EN.md) · **中文**

Pearl（PRL）挖矿软件，支持 V3 和 V4 FP8。适用于 Windows x64、Linux x64 和 HiveOS。开发者费率为 1%。

**下载** · [GitHub](https://github.com/danusha2345/danusha-pearl-miner/releases) · [GitLab](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases)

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
- 使用 `--cclk`、`--mclk` 和 `--pl` 手动调整频率和功耗上限。自动降压使用 `--find-undervolt`。

RTX 5090 核心固定在 1650 MHz 时，将显存频率从 13,801 MHz 降至 810 MHz，V3 算力保持在 275 TH/s，显卡功耗从 238 W 降至 226 W。V4 FP8 测试中，将显存频率降至 7001 MHz 后，能效提高了 3.8% 至 4.2%。以上均为离线测试。

[调优指南（英文）](TUNING_GUIDE_EN.md) · [计算器](https://danusha2345.github.io/danusha-pearl-miner/)
