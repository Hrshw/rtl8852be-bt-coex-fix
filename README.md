# RTL8852BE 2.4 GHz Wi-Fi + Bluetooth Coexistence Fix (Linux / `rtw89`)

Fixes severe 2.4 GHz Wi-Fi throughput throttling, upload collapse, and 300–700 ms ping spikes on Realtek **RTL8852BE** laptops (such as Lenovo LOQ, IdeaPad, HP Victus, and Asus TUF) when **Bluetooth A2DP audio + BLE/HID devices** are connected simultaneously on Linux.

## Root Cause
On shared-antenna 2.4 GHz setups, `coex.c` in `rtw89` triggers two bottlenecks when A2DP and HID devices are active together:
1. `_action_bt_a2dp_hid()` selects `BTC_CXP_PAUTO_TDW1B1` with `W1=20 ms` / `B1=250 ms`, flooding the router with `NULL-0`/`NULL-1` power-save frames (`rx_flow_ctrl:1`, `txflctrl:1`) that stall TCP upload and cause high ping jitter.
2. `_set_wl_tx_limit()` hits `hid->pair_cnt > 1` on dual-profile BLE mice and clamps Wi-Fi transmit bursts to `1000 us` / `7` retries.

## What This Patch Does
Applies cleanly on top of [`morrownr/rtw89`](https://github.com/morrownr/rtw89) (DKMS) and exposes five live-tunable module parameters under `/sys/module/rtw89_core_git/parameters/`:
- `btc_a2dp_policy`: `0=PAUTO`, `1=AUTO_TDW1B1` (recommended), `2=OFF_BWB0`, `3=OFF_BWB1`, `4=OFF_EQ0`, `5=OFF_EQ1`, `6=OFF_BWB3`
- `btc_a2dp_hid_w1`: Wi-Fi `W1` slot duration in ms (stock `20`, recommended `40`)
- `btc_a2dp_hid_b1`: Max BT `B1` slot duration in ms (recommended `250` to prevent `a2dp_late` audio drops)
- `btc_tx_limit_us`: Wi-Fi TX time limit in us when BT HID is active (stock `1000`, recommended `1500`)
- `btc_tx_retry_max`: Wi-Fi TX retry limit when BT HID is active (stock `7`, recommended `12`)

Tested on **Pop!_OS 26.04 (Linux 7.2.15)** with `rtw8852b_fw-2.bin` (`0.29.29.18`) and Coex `9.24.2`.

## Installation

1. **Install prerequisites:**
```bash
sudo apt update && sudo apt install -y build-essential dkms git linux-headers-$(uname -r)
```

2. **Clone `morrownr/rtw89` and apply the patch:**
```bash
git clone --depth 1 https://github.com/morrownr/rtw89.git
cd rtw89
git apply /path/to/rtl8852be-bt-coex-fix/rtw89-a2dp-hid-coex.patch
```

3. **Install via DKMS:**
```bash
sudo rm -rf /usr/src/rtw89-7.3
sudo cp -r "$PWD" /usr/src/rtw89-7.3
sudo dkms add -m rtw89 -v 7.3
sudo dkms build -m rtw89 -v 7.3
sudo dkms install -m rtw89 -v 7.3
```

4. **Copy the `modprobe.d` configs and cold-boot:**
```bash
sudo cp /path/to/rtl8852be-bt-coex-fix/modprobe.d/*.conf /etc/modprobe.d/
sudo update-initramfs -u
sudo poweroff
```
Wait 10 seconds, then power back on.

## Verify
```bash
lsmod | grep rtw89_8852be_git
grep -H . /sys/module/rtw89_core_git/parameters/btc_*
```

## Rollback to Stock Driver
```bash
sudo dkms remove -m rtw89 -v 7.3 --all
sudo rm -rf /usr/src/rtw89-7.3 /etc/modprobe.d/rtw89.conf /etc/modprobe.d/btusb-coex.conf
sudo update-initramfs -u
sudo poweroff
```

## License
The `coex.c` patch is dual-licensed under `GPL-2.0-only OR BSD-3-Clause`, matching upstream `rtw89`.
