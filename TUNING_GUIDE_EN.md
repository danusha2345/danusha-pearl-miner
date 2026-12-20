<p align="center">
  <a href="TUNING_GUIDE.md">Русский</a> | <b>English</b> · <a href="README_EN.md">← Back to README</a>
</p>

# 📘 `danusha Pearl Miner` Tuning Guide (Automatic & Manual Setup)

> **v0.2.6** · The V3 console now shows completed work per second for each GPU (`rate=wall`). It uses a latency estimate (`rate=latency`) until enough samples arrive. The `batches` field counts batches in the window, and `latency_ths` shows the previous latency estimate. Only the display changed. Mining speed, autotuning and the watchdog are unchanged.

Configure your GPUs in **1 minute** for silent home mining, maximum power efficiency (`TH/W`), or peak hashrate — natively inside the miner, without third-party tools like MSI Afterburner.

> 💡 **Interactive Power & Profit Calculator:** find the best `TH/s ↔ W ↔ TH/W` operating point for your electricity rate → **[danusha2345.github.io/danusha-pearl-miner](https://danusha2345.github.io/danusha-pearl-miner/)**

---

## Quick Mode Picker (10 Seconds)

| Goal | Flag to Add | What It Does |
| :--- | :--- | :--- |
| **Silent & cool (home PC)** | `--preset quiet` | Low core clock + `405/810` mem lock + auto `--fan-eco --target-temp 58 --fan-max 45` |
| **Lowest watts / high power cost** | `--preset eco --fan-eco` | Peak efficiency (`TH/W`): up to **1.614 TH/W** on RTX 5060 Ti (`39 W`), **1.464 TH/W** on RTX 5080 |
| **24/7 sweet spot** | `--preset balanced --fan-eco` | Best balance of hashrate and power draw |
| **Maximum hashrate** | `--preset max` | High clocks for cheap electricity |
| **Auto-tune your exact silicon** | `--find-undervolt --save-profile rig.json` | Finds stable undervolt with a safe `-30 MHz` 24/7 margin and saves a JSON profile |
| **Verify GPU & VRAM stability** | `--gpu-test quick` / `--mem-test quick` | Checks Compute SDC, Vdroop pulses, 4 VRAM patterns & GDDR6X/7 EDC replays (`0=PASS`, `2=WARN`, `1=FAIL`) |
| **Reset all GPUs to stock** | `--reset-gpus` | Instantly restores stock clocks, offsets, PL, fans, and VF curve, then exits |

> ⚠️ **Permissions:** applying clocks/undervolt/PL requires **Run as Administrator** on Windows and `sudo` on Linux (HiveOS already runs with the required privileges).

---

## Path 1: Automatic Setup (1 Minute)

### Step 1: Built-In Presets (`--preset`)

Verified presets are built in for **18 GPU models**:
- **RTX 50-series (Blackwell):** `RTX 5090`, `RTX 5080`, `RTX 5070 Ti`, `RTX 5070`, `RTX 5060 Ti`, `RTX 5060`, `RTX PRO 6000`
- **RTX 40-series (Ada):** `RTX 4090`, `RTX 4080 SUPER`, `RTX 4080`, `RTX 4070 Ti SUPER`, `RTX 4070 Ti`, `RTX 4070 SUPER`, `RTX 4070`, `RTX 4060 Ti`
- **RTX 30-series (Ampere):** `RTX 3090`, `RTX 3080 Ti`, `RTX 3060 Ti`

**Windows (eco mode + lowest-ping pool auto-selection + per-GPU watchdog):**
```bat
danusha_pearl_miner.exe -o ssl://prl.kryptex.network:8048 -o ssl://stratum-ru.suprnova.cc:3374 --pool-auto-ping -u YOUR_WALLET -w rig1 --preset eco --fan-eco --watchdog
```

**Home PC (silent + auto-pause when gaming / 3D / LLM):**
```bat
danusha_pearl_miner.exe -o ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w home_pc --preset quiet --yield-gpu
```

**Linux:**
```bash
sudo ./danusha-pearl-miner -o ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1 --preset eco --fan-eco --watchdog
```

---

### Step 2: Safe 24/7 Auto-Undervolt (`--find-undervolt`) & Saved Profiles

Every GPU has different silicon quality. Built-in `--find-undervolt`:
1. Measures your **Stock** baseline (`TH/s` and `W`).
2. Safely steps core offset upward to locate the stability limit.
3. Automatically backs off by **`--uv-margin 30`** (default `-30 MHz` 24/7 safety margin so your rig stays rock-solid overnight).
4. Prints a clear **`Stock vs Tuned`** comparison box and can save your per-GPU settings to JSON (`--save-profile`).

**Scan and save profile:**
```bat
danusha_pearl_miner.exe --find-undervolt --uv-margin 30 --save-profile rig.json -d 0,1
```

**Daily launch with one flag:**
```bat
danusha_pearl_miner.exe --profile rig.json -o ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1 --fan-eco --watchdog
```

> 💡 Any explicit CLI flag (e.g. `--pl 110`) overrides the value from `--profile`.

---

### Step 3: 1-Click HiveOS Setup (Custom Miner)

1. In HiveOS go to **Flight Sheets** → choose **PRL** and your wallet.
2. Select **Miner: Custom** → **Setup Miner Config**:
   - **Miner name:** `danusha_pearl_miner`
   - **Installation URL:** paste the `danusha_pearl_miner-0.2.6-hiveos.tar.gz` URL from [GitHub Releases](https://github.com/danusha2345/danusha-pearl-miner/releases) (or the [GitLab Releases](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases) mirror). Builds use static CUDA runtime (`-cudart static`), universal fatbins (`sm_80..sm_120` + PTX `compute_80`), and `GLIBC <= 2.34` (Ubuntu 22.04+, HiveOS).
   - **Wallet and worker template:** `%WAL%.%WORKER_NAME%`
   - **Pool URL:** e.g. `ssl://prl.kryptex.network:8048`
   - **Extra config arguments** *(recommended)*:
     ```text
     --preset eco --fan-eco --watchdog
     ```
3. Save and apply the Flight Sheet.

> 🔧 **HiveOS download troubleshooting:** SSH into your rig and run `wget --spider <URL>`. If GitHub is blocked/slow on your ISP, use the GitLab mirror URL from the release notes. For **RTX 50xx (Blackwell)** GPUs, use NVIDIA driver **R570+** (`575+` / `580+` recommended).

---

## Path 2: Manual Precision Tuning (Pro & Mixed Multi-GPU Rigs)

### Flag Reference

| Flag | Purpose | Pearl **V3** Tip | Pearl **V4 (FP8)** Tip |
| :--- | :--- | :--- | :--- |
| `--cclk` | Lock core clock (MHz) | Cuts voltage & watts (e.g. `1800–2400`) | Cuts watts; tune by `TH/W` |
| `--coff` | Core clock offset (MHz) | Primary undervolt lever (`+180..+360`) | Same (`+150..+300`) |
| `--mclk` | Lock memory clock (MHz) | **`405`** or **`810`** saves `20–40 W`! | **Keep stock!** (never `< 3000`) |
| `--moff` | Memory offset (MHz) | `-2000` (when not locking `--mclk`) | `0` (stock) |
| `--pl` | Power limit (W) | Upper safety cap (e.g. `120`, `180`, `280`) | Upper safety cap |
| `--vf-lock-mv` | Per-point VF curve lock (mV, **Windows**) | Native NVAPI curve lock (no Afterburner) | Same |

> 🛡️ **Built-in Pearl V4 Memory-Floor Guard:** Pearl V4 (FP8) needs memory bandwidth. Leaving `--mclk 405` or `810` active on V4 cuts speed by `70–87%`. The miner **automatically skips `--mclk < 3000` on V4** unless you explicitly pass `--force-low-mclk`.

---

### 4-Step Manual Tuning Workflow

1. **Lock memory (V3 only):** start with `--mclk 405` (or `810` if your card rejects `405`).
2. **Lock core clock (`--cclk`):** pick a target frequency from the [calculator](https://danusha2345.github.io/danusha-pearl-miner/) (e.g., `~2100 MHz` on RTX 5070 Ti eco, `~1950–2100 MHz` on RTX 5060 Ti, `~1575–1725 MHz` on RTX 3090).
3. **Step `--coff` up by `+30 MHz`** (`+150` → `+180` → `+210`...) while power drops and shares stay 100% clean; once you find the limit, **back off by `-30 MHz`** for 24/7 stability.
4. **Enable quiet fans & watchdog:** `--fan-eco --target-temp 55 --watchdog`.

---

### Mixed Rigs & Silicon Lottery (Per-GPU Comma-Separated Lists)

All core tuning flags accept **comma-separated per-GPU values** mapped in order to your selected `-d` devices:
- Supported: `--cclk`, `--coff`, `--mclk`, `--moff`, `--pl`, `--preset`, `--vf-lock-mv`, `--fan`.
- A single value (e.g. `--mclk 405`) applies to **all** selected GPUs.
- An empty slot, `-`, or `auto` skips that GPU (keeps stock).

**Example 1 — 3 identical cards with different silicon quality:**
```bash
./danusha-pearl-miner -d 0,1,2 -o ssl://prl.kryptex.network:8048 -u WALLET -w rig1 \
  --cclk 2100 --coff 330,240,285 --mclk 405 --pl 130 --fan-eco --watchdog
```

**Example 2 — Mixed rig (`GPU 0` RTX 5070 Ti, `GPU 1` RTX 5060 Ti, `GPU 2` RTX 4070):**
```bash
./danusha-pearl-miner -d 0,1,2 -o ssl://prl.kryptex.network:8048 -u WALLET -w mixed_rig \
  --preset eco,quiet,balanced --fan-eco --watchdog
```

**Example 3 — Leave `GPU 1` at stock:**
```bash
./danusha-pearl-miner -d 0,1,2 -o ssl://prl.kryptex.network:8048 -u WALLET -w rig1 \
  --coff 300,,270 --pl 140,-,130
```

---

### Fans, Per-GPU Watchdog & Guaranteed Clean Reset

- **Quiet fans (`--fan-eco`):** smoothly holds `--target-temp 55` with `3%` hysteresis (Blackwell GSP-safe). Optional bounds: `--fan-min 35 --fan-max 75`, or fixed `--fan 65,70`.
- **Per-GPU Watchdog (`--watchdog`):** if a single GPU hangs, the miner restarts and steps down clocks **only on that GPU** while the rest of the rig keeps mining uninterrupted, alerting both console and Web UI (`:4067`).
- **Clean exit & `--reset-gpus`:** on `Ctrl+C` / `SIGTERM`, the miner resets `coff=0` with a `0.25 s` Blackwell GSP-safe settle delay before restoring clocks, PL, fans, and VF curve, printing `[danusha] Clean exit: restored stock GPU settings on GPU ...`. Need to clear stuck settings left by another miner? Run:
  ```bash
  danusha_pearl_miner.exe --reset-gpus
  ```

---

### Platform-Specific Advanced Tuning

- **Verified `v0.2.4` Power-Limit Sweet Spots:**
  - **RTX 5090 (`sm_120`):** V3 at `475 W PL` → **`425.74 TH/s @ 475 W (0.896 TH/W, 97.6% TC)`**, `500 W PL` → **`440.8–443+ TH/s`**; V4 (FP8) at `500 W PL` → **`406.20 TH/s @ 487.1 W (0.834 TH/W)`**, `400 W PL` → `319.06 TH/s @ 382.9 W (0.833 TH/W)`.
  - **RTX 4090 (`sm_89`):** V3 at `450 W PL` → **`353.20 TH/s @ 440.2 W (0.802 TH/W)`**; V4 (FP8, `v=6`) → **`317.13 TH/s @ 392.2 W (0.809 TH/W)`** (**+32.3%** vs `v0.2.3`).
  - **RTX 5080 (`sm_120`, `250 W PL`):** V3 → **`215.39 TH/s @ 250.0 W (0.862 TH/W, 97.4% TC)`**; V4 (FP8, `v=8`) → **`195.64 TH/s @ 238.5 W (0.820 TH/W)`** (**+50.3%** vs `v0.2.3`).
  - **RTX 3090 (`sm_86`):** simple V3 sweet spot with `--pl 260` → **`121.4 TH/s @ 259.5 W (0.468 TH/W, +15.3% TH/W)`** vs stock (`~140.6 TH/s`).
- **Peak Efficiency Controls (`--xbar-ratio`, `--power-save`, `--eff-tune`):**
  On Ampere/Ada/Blackwell (Windows & Linux), RMControl XBAR scaling (`--xbar-ratio 0.6` drops RTX 3090 `MSVDD` from `937 mV` to `750 mV`), kernel `--power-save 0..3`, and the 4-stage online `--eff-tune 3.0` auto-tuner maximize `TH/W` (verify support with `--nvrm-probe`). RTX 3090 example (`124.7 TH/s @ 162 W`, `0.770 TH/W` gross):
  ```bat
  danusha_pearl_miner.exe -o ssl://stratum-ru.suprnova.cc:3374 -u WALLET -w 3090 --cclk 1500 --coff 200 --mclk 405 --xbar-ratio 0.6 --power-save 2
  ```
- **Windows NVAPI VF curve lock (`--vf-lock-mv`):** `--cclk 1650 --vf-lock-mv 750 --mclk 810`
- **Linux system power saver (`--deep-eco` / `--pcie-gen 2`):** lowers PCIe link gen and disables unused HDA/USB controllers (requires root).
- **AMD Radeon RX (Linux ROCm 7+, RDNA3/RDNA4):** `--backend hip --amd-vo -60 --amd-sclk 2400 --amd-soc-floor`
- **Intel Arc XMX (Linux oneAPI `[experimental]`):** `--backend xmx --pl 140 --cclk 2100`

---

## FAQ

1. **Will my GPU stay stuck undervolted after exit?** No — clean exit restores stock clocks/PL/fans/VF curve automatically, and `--reset-gpus` resets everything on demand.
2. **How do RTX 30/40/50 GPUs perform on Pearl V4 (FP8)?** In **`v0.2.4`**, **RTX 40xx (`sm_89`)** runs native FP8 Tensor Core `v=6` (`128×128 4w 3-stage`), pushing **RTX 4090** to **`317.13 TH/s @ 392.2 W (0.809 TH/W)`** (**+32.3%** vs `v0.2.3`). **RTX 50xx (`sm_120`)** runs TMA `v=8` (`elect.sync` + L2 super-tile swizzle), hitting **`406.20 TH/s @ 487.1 W`** on RTX 5090 and **`195.64 TH/s @ 238.5 W`** on RTX 5080 (250 W PL). **RTX 30xx (`sm_86`)** lacks hardware FP8 (runs SIMT), so Pearl V3 remains optimal on Ampere (RTX 3090 PL 260 W sweet spot: `121.4 TH/s @ 259.5 W`, `0.468 TH/W`). With `--algo auto`, the miner switches automatically when your pool activates V4.
3. **How do I prevent pool disconnects?** Pass multiple `-o` pools with `--pool-auto-ping` for automatic lowest-latency selection and seamless failover.
4. **Web dashboard?** Add `--api-port 4067` and open `http://127.0.0.1:4067`.
