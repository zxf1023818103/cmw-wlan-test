# cmw-wlan-test

**Pure-SCPI WLAN signaling test automation for the Rohde & Schwarz CMW-500.**

A [Claude Code](https://claude.com/claude-code) skill (+ reusable Python) that turns an
R&S CMW-500 radio communication tester into a fully scriptable Wi-Fi **transmit / receive**
test bench — no instrument GUI, no VISA/IO-Libraries. It drives the CMW over a raw SCPI
socket and drives the DUT's serial console over WinRM, so an entire per-channel /
per-rate measurement matrix runs unattended from the command line (or from a natural-language
request inside Claude Code).

> Built and hardened against real firmware **CMW `Base V3.7.40` / `WLAN Sig/Meas V3.7.32`**,
> with Realtek Ameba / Ai-Thinker Wi-Fi modules as the DUT.

📄 **管理层简报（中文）** — 《一句话，测完一块 Wi-Fi 模组》高层视角价值介绍：[`docs/briefing.zh.md`](docs/briefing.zh.md)（样式版 [`docs/briefing.html`](docs/briefing.html)）。

---

## What it measures

| Capability | How |
|---|---|
| **TX burst power** | PG1 ICMP flood + `SENSe:...:UESinfo:RXBPower?` sampling |
| **EVM / CF error / IQ imbalance** | Multi-Eval (CSP + RXFrameTrigger), OFDM & DSSS decoders |
| **Spectral flatness** | `SFLatness:AVERage?` — 5 subcarrier-deviation values |
| **RX sensitivity** | PER sweep over `BOPower` to find the 50 % / 10 % cliff |

Coverage: **802.11 b (CCK) / g (OFDM) / n (HT MCS1-7)**, on **2.4 GHz** (BSTD/GSTD/GNST)
and **5 GHz** (ASTD/ANST), BW20 single-stream. Multiple DUT firmwares supported
(`AT+WLCONN` @ 1.5 Mbps and `AT+WJAP` @ 921600).

---

## Bench topology

```
   Wi-Fi module (DUT)
        │  antenna port ── coax (~1 dB, EATT-compensated)
        ▼
   R&S CMW-500  ── emulated WLAN AP (SSID CMW-AP)
        │  SCPI  :5025   (raw TCP socket ← test host)
        │  WinRM :5985   (PowerShell drives DUT serial ← test host)
        ▼
   DUT serial console (USB-serial on the CMW): AT+WLCONN / AT+WJAP
```

The test host (WSL / Linux) reaches the CMW's SCPI port directly and, via WinRM, opens the
DUT's serial port on the instrument's internal Windows to send AT commands (associate the
module to the emulated AP, generate traffic).

---

## The core workflow

1. **Bring-up** — route `SCELl RF2C,RX1,RF2C,TX1`, AP mode, SSID + WPA2, `EATT = 1 dB`,
   `EPEPower ≥ 30`, then `STATe ON` (poll ~15 s to ON).
2. **Associate the DUT** — send `AT+WLCONN` / `AT+WJAP` over serial; confirm via `DRATe?`.
3. **Force the target rate** — `DFRControl` + `SRATes` make the AP advertise/transmit only
   the target rate so the DUT sits on CCK11 / OFDM54 / MCS7.
4. **Flood + sample** — PG1 ICMP keeps the DUT transmitting; read power via `RXBPower?`
   or run Multi-Eval for EVM.

---

## Repo layout

```
SKILL.md                       # the Claude Code skill: full SOP + FW 3.7.40 gotchas
scripts/
  wlan_bringup.py              # Sig1 STATe ON + state verify
  wlan_tx_power.py             # PG1 flood + RXBPower sampling
  wlan_multi_eval.py           # EVM / CF / IQ + spectral flatness (CSP)
  wlan_rx_sensitivity.py       # PER sweep, 5 dB coarse
  wlan_rx_fine.py              # PER sweep, 1 dB fine
  wlan_rx_keepalive.py         # PER sweep with PG1 keep-alive
  wlan_ch1_multirate.py        # all 8 rates on ch1 (4 CCK + 4 OFDM)
  wlan_ch1_ofdm54.py           # focused 54 Mbps OFDM
  wlan_mcs_test.py             # HT MCS1-7
  wlan_tx_matrix_122.py        # channel × rate TX-power matrix (DUT-generic)
  wlan_tx_wjap_122.py          # single-rate driver for AT+WJAP modules
  wlan_full_compliance.py      # full TX+RX matrix w/ checkpoint/resume
  generate_matrix_report.py    # CSV → Markdown pivot table
  generate_matrix_compare.py   # two-run before/after delta report
  generate_compliance_report.py
```

---

## Configuration

The published scripts have their bench-specific values **redacted to placeholders** —
set them for your own bench before running:

| Placeholder | Meaning |
|---|---|
| `192.0.2.10` | CMW-500 management IP (SCPI :5025 / WinRM :5985) |
| `<CMW_WINRM_USER>` / `<CMW_WINRM_PASS>` | WinRM credentials of the instrument's Windows |
| `DUT_COM` / `DUT_BAUD` | DUT serial port + baud (env-configurable) |

Dependencies: `pyvisa` + `pyvisa-py` (raw-socket SCPI, no VISA install needed) and `pywinrm`.

```bash
pip install pyvisa pyvisa-py pywinrm
```

> WSL note: strip `http_proxy`/`https_proxy` env vars before running — a system proxy
> will otherwise hijack LAN traffic to the instrument.

---

## Usage

```bash
# associate the DUT, then run a 7-channel × 3-rate TX-power matrix
DUT_COM=COM28 DUT_BAUD=921600 JOIN_CMD="AT+WJAP=CMW-AP,12345678" \
  python3 scripts/wlan_tx_matrix_122.py "1,6,13,36,64,149,165"

# turn the CSV into a Markdown report
MATRIX_CSV=wlan_tx_matrix.csv python3 scripts/generate_matrix_report.py
```

Inside **Claude Code**, invoking the `cmw-wlan-test` skill lets you just say what to
measure ("test ch1/6/13 CCK11, OFDM54 and MCS7 TX power") and it runs bring-up →
associate → force-rate → measure → report, automatically working around the firmware traps.

---

## Why this exists (FW 3.7.40 hard-won lessons)

`SKILL.md` is the real value: this firmware is older than most R&S example scripts assume,
so almost every "obvious" SCPI path has a trap. A few that are documented inline:

- **Rate forcing** — PG1's PHY rate is set by `DFRControl`, *not* `PER:FDEF`; and whether
  the DUT can climb to 54M/MCS7 depends on the AP's advertised `SRATes` set. An all-`DIS`
  OFDM rate set silently pins the DUT to 6 Mbps on 5 GHz.
- **Security syntax** — `SECurity:TYPE W2P` errors `-109`; the working form is one command:
  `SECurity:PASSphrase W2P,"<passphrase>"` (sets type + key together).
- **Decoder memory** — `MEAS1:ISIGnal:STANdard` persists between measurements; forget to set
  it back to `LOFDm` after a CCK run and every OFDM burst reads `NCAP` while `reliab` stays 0.
- **Don't `*RST`, don't close the app window** — an undefined header stalls the whole SCPI
  subtree for 30-60 s; wait it out. Changing `BOPower`/`EPEPower` while `STATe ON` drops the DUT.

---

## Disclaimer

Bench IPs, hostnames and credentials in this repo are **placeholders** (redacted from the
original). Not affiliated with or endorsed by Rohde & Schwarz. Provided as-is for
engineers building their own CMW-500 WLAN test automation.
