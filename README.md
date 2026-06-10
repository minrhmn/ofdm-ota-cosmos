# OFDM Over-the-Air on COSMOS/ORBIT

End-to-end OFDM transmit → capture → postprocess pipeline for over-the-air (OTA) SNR and BER measurements on the [COSMOS](https://cosmos-lab.org) / [ORBIT](https://orbit-lab.org) wireless testbed using USRP X310 SDRs at sub-6 GHz.

## Overview

```
┌──────────────┐         OTA @ sub-6 GHz         ┌──────────────┐
│   TX Node    │ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ▶  │   RX Node    │
│  (X310/PCIe) │                                 │  (X310/PCIe) │
│              │                                 │              │
│  tx_ofdm_ota │                                 │ rx_capture   │
│     .py      │                                 │    _ota.py   │
└──────────────┘                                 └──────┬───────┘
       ▲                                                │
       │                                           .npz files
  tx_waveform.npz                                       │
       ▲                                                ▼
       │                                         ┌────────────────┐
 ofdm_frame_gen.py                               │  Laptop/PC     │
                                                 │                │
snr_sweep.sh ◀── runs from  ORBIT/COSMOS console │  postprocess   │
                                                 │   .ipynb       │
                                                 └────────────────┘
```

The pipeline has four stages:

1. **Generate** a known OFDM waveform offline (`ofdm_frame_gen.py`)
2. **Transmit** continuously from a TX node and **capture** IQ samples on an RX node (`tx_ofdm_ota.py`, `rx_capture_ota.py`), automated across multiple TX gain levels via a shell script (`snr_sweep.sh`)
3. **Pull** the `.npz` capture files to a local machine/server
4. **Postprocess** — frame sync, CFO correction, channel estimation, equalization, SNR/BER computation (`snr_sweep_postprocess.ipynb`)

## OFDM Frame Structure

Each frame is 16 OFDM symbols × 320 samples = **5120 samples**.

```
Symbol:  [Preamble] [Pilot0] [D0] [D1] ... [D11] [Pilot1] [Guard]
Index:       0         1       2    3         13     14       15
```

| Symbol | Type | Content | Purpose |
|--------|------|---------|---------|
| 0 | Preamble | BPSK on 192 SCs | Cross-correlation frame sync |
| 1 | Pilot0 | BPSK on 192 SCs | LS channel estimation |
| 2–13 | Data | QPSK on 192 SCs | Payload (4608 bits/frame) |
| 14 | Pilot1 | BPSK on 192 SCs | CFO tracking |
| 15 | Guard | Zeros | Inter-frame gap |

**OFDM parameters:** FFT = 256, CP = 64, occupied subcarriers = 192 (DC null), sample rate = 50 MSps, center frequency = 3.5 GHz.

## Repository Structure

```
.
├── ofdm_frame_gen.py              # Generate TX waveform → tx_waveform.npz
├── tx_ofdm_ota.py                 # TX: stream waveform via UHD (runs on TX node)
├── rx_capture_ota.py              # RX: capture IQ samples via UHD (runs on RX node)
├── snr_sweep.sh                   # Automated TX gain sweep (runs from ORBIT console)
├── snr_sweep_postprocess.ipynb    # Offline analysis notebook (runs on laptop)
├── requirements.txt               # Python dependencies (laptop)
└── README.md
```

## Prerequisites

### Testbed

- **ORBIT/COSMOS account** — request access at [orbit-lab.org](https://www.orbit-lab.org)
- **Two X310 nodes** with SBX-120, CBX-120, or UBX-160 daughterboards (any combinations or any usrp)
- Nodes connected via **PCIe** (`resource=RIO0`) or **10G Ethernet** (`addr=192.168.40.2`), or USB for B200 series usrps
- **External 10 MHz reference** distributed to both nodes (standard on ORBIT grid racks) — or use `--ref internal` if unavailable

### On the ORBIT nodes (TX and RX)

- Python 3.8+
- UHD 4.x with Python bindings (`import uhd`)
- NumPy

A pre-built ORBIT image with UHD 4.6 + Python bindings is available on the testbed. From the ORBIT console:

```bash
omf load -i mr1983_ota_ofdm.ndz -t <your-tx-node>,<your-rx-node>
```

### On your laptop/any server, keep the colleced data together (postprocessing)

```bash
pip install -r requirements.txt
```

Requires: NumPy, SciPy, Matplotlib, Jupyter.

## Quick Start

### 1. Generate the TX waveform (once, on any machine, simple do in tx node)

```bash
python3 ofdm_frame_gen.py --n-frames 500 --out tx_waveform.npz
```

Copy `tx_waveform.npz` to the TX node: (if you didn't run in node)

```bash
scp tx_waveform.npz <user>@<console>:
ssh <user>@<console> "scp tx_waveform.npz root@<tx-node>:~/sb2_ota/"
```

### 2. Run a single TX/RX capture

Open two terminals from the ORBIT console.

**Terminal 1 — TX node:**

```bash
python3 tx_ofdm_ota.py 
# Transmitting... Ctrl+C to stop
```

**Terminal 2 — RX node:**

```bash
python3 rx_capture_ota.py 
```

### 3. Run an automated SNR sweep

Edit `snr_sweep.sh` to set your node names:

```bash
TX_HOST="root@node3-1"
RX_HOST="root@node3-20"
```
Then run from the console:

```bash
bash snr_sweep.sh run1
```
This sweeps TX gain [31, 29, 27, 25] dB, captures 1 s per point (with 5 s settling), and records a noise-floor capture with no TX signal. (you can also edit/increase the gain points as you change usrp) 

### 4. Pull data to your laptop

```bash
scp -r -A -J <user>@<console> root@<rx-node>:/root/snr_sweep ./
scp -r -A -J <user>@<console> root@<tx-node>:/root/snr_sweep ./
```
will pull the files in your laptop (if windows, check in users in local disk: C)
### 5. Postprocess

Open `snr_sweep_postprocess.ipynb` in Jupyter. Set the paths in Cell 1 and run all cells. Output includes a summary table, BER vs. SNR curves, QPSK constellations, channel frequency response, and per-subcarrier SNR.

## Script Reference

### `ofdm_frame_gen.py`

Generates a deterministic OFDM waveform with known preamble, pilots, and data bits. Output is a `.npz` file containing the time-domain waveform plus all frequency-domain reference symbols needed for postprocessing.

| Argument | Default | Description |
|----------|---------|-------------|
| `--fft` | 256 | FFT size |
| `--cp` | 64 | Cyclic prefix length |
| `--rate` | 50e6 | Sample rate (Hz) |
| `--freq` | 3.5e9 | Center frequency (Hz) |
| `--n-frames` | 500 | Number of frames in waveform |
| `--seed` | 42 | RNG seed (deterministic data bits) |
| `--tx-scale` | 0.3 | Peak amplitude scaling |
| `--out` | `tx_waveform_v2.npz` | Output file |

### `tx_ofdm_ota.py`

Streams the waveform continuously via UHD. Normalizes to 0.8 peak (avoid DAC clipping). Supports internal, external, or GPSDO clock references.

| Argument | Default | Description |
|----------|---------|-------------|
| `--args` | `type=x300,resource=RIO0` | UHD device args |
| `--waveform` | `tx_waveform.npz` | Waveform file |
| `--gain` | 31.5 | TX gain (dB) |
| `--rate` | *(from .npz)* | Override sample rate |
| `--freq` | *(from .npz)* | Override center frequency |
| `--ref` | `external` | Clock source: `internal`, `external`, `gpsdo` |

### `rx_capture_ota.py`

Captures a fixed duration of IQ samples. Includes a configurable **settling time** — receives and discards samples before recording, letting DC offset calibration and filters stabilize.

| Argument | Default | Description |
|----------|---------|-------------|
| `--args` | `type=x300,resource=RIO0` | UHD device args |
| `--rate` | 50e6 | Sample rate (Hz) |
| `--freq` | 3.5e9 | Center frequency (Hz) |
| `--gain` | 31.5 | RX gain (dB) |
| `--duration` | 2.0 | Capture duration (s) |
| `--settle` | 0.5 | Settling/flush time (s) |
| `--out` | `rx_capture.npz` | Output file |
| `--ref` | `external` | Clock source |

### `snr_sweep.sh`

Automates the full sweep from the ORBIT console: for each TX gain, starts TX, waits, captures on RX, stops TX. Also captures a noise-floor file with no TX signal.

| Variable | Default | Description |
|----------|---------|-------------|
| `TX_HOST` | `root@node3-1` | TX node SSH target |
| `RX_HOST` | `root@node3-20` | RX node SSH target |
| `TX_GAINS` | `(31 29 27 25)` | TX gain sweep points (dB) |
| `RX_GAIN` | 31.5 | Fixed RX gain (dB) |
| `RX_SETTLE` | 5.0 | Settling time (s) |
| `RX_DURATION` | 1.0 | Capture duration (s) |

### `snr_sweep_postprocess.ipynb`

Jupyter notebook with one processing step per cell:

| Cell | Step |
|------|------|
| 1 | Imports + paths |
| 2 | Load TX reference |
| 3 | Noise floor (active subcarriers only) |
| 4 | QPSK demodulator |
| 5 | Full pipeline function |
| 6 | Process all captures |
| 7 | Summary table |
| 8 | BER vs TX gain / SNR |
| 9 | QPSK constellation |
| 10 | Channel frequency response |
| 11 | Per-subcarrier SNR |

## Adapting to Your Setup

**Different nodes:** Change `TX_HOST` and `RX_HOST` in `snr_sweep.sh`, and `--args` in the Python scripts if your USRPs connect via 10G Ethernet (`--args "addr=192.168.40.2"`) instead of PCIe.

**Different daughterboards:** The gain range (0–31.5 dB, 0.5 dB step) is the same for SBX-120, CBX-120, and UBX-160. The frequency range differs — ensure your board covers your target frequency.

**No external 10 MHz reference:** Pass `--ref internal` to both TX and RX scripts. You will see a residual carrier frequency offset (CFO) of up to a few kHz between TX and RX, which the postprocessing pipeline corrects via pilot-based CFO estimation.

**B200/B205mini:** Change `--args "type=b200"`. Note that USB-based USRPs may overflow at 50 MSps — reduce `--rate` to 20 MSps or lower.

## Acknowledgments

This work is supported by NSF Award [#2328260](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2328260) (NextGEM). Experiments are conducted on the [COSMOS](https://cosmos-lab.org) and [ORBIT](https://orbit-lab.org) testbeds at WINLAB, Rutgers University.

## License

MIT
