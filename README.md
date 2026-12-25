# BIMTOOLS Releases

Public binary releases for **BIMTOOLS** on **Native Instruments Maschine+** standalone.

## Latest Release: `BIMTOOLS v1.1.0` (`Airplay` + `Bluetooth`)

Download **`BIMTOOLS-v1.1.0-maschine-plus.tar.gz`** from the [Releases](../../releases) tab.

### Included
- **`BIMTOOLS AirplayIN.vst3`** (vendor `BIMTOOLS`) — Headless VST3 instrument reading `/tmp/airplay.pcm` with `Gain` (`0–200%`) and `Mute`, selectable as **Sampling → Source: Internal**.
- **`BIMTOOLS Airplay`** (`shairport-sync` + `shairport-sync.conf`) — Cross-compiled AirPlay receiver for Maschine+ NativeOS outputting live stereo PCM to `/tmp/airplay.pcm`.
- **`BIMTOOLS BluetoothIN.vst3`** (vendor `BIMTOOLS`) — Headless VST3 instrument reading `/tmp/bt.pcm` with `Gain` (`0–200%`) and `Mute`, selectable as **Sampling → Source: Internal**.
- **`BIMTOOLS Bluetooth`** (`bluealsad` + `bluealsa-aplay`) — Cross-compiled Bluetooth A2DP sink and PCM bridge for Maschine+ NativeOS outputting live stereo PCM to `/tmp/bt.pcm`.
- **`start_bimtools.sh`** — Idempotent launcher that starts **only** `BIMTOOLS Airplay` and `BIMTOOLS Bluetooth` (no changes to the read-only rootfs).
- **`LICENSE`** & **`THIRD-PARTY-NOTICES.txt`** (full open-source credits)

### Quick Install on Maschine+
1. Copy `BIMTOOLS AirplayIN.vst3` and `BIMTOOLS BluetoothIN.vst3` to `/run/media/mmcblk0p1/Native Instruments/VST/` and rescan **Custom VSTs**.
2. Copy `shairport-sync` and `shairport-sync.conf` to `/run/media/mmcblk0p1/Native Instruments/shairport-sync/`.
3. Copy `bluealsad` and `bluealsa-aplay` to `/run/media/mmcblk0p1/Native Instruments/bluetooth/`.
4. Copy `start_bimtools.sh` to `/run/media/mmcblk0p1/Native Instruments/` and run it over SSH:
   ```bash
   chmod +x "/run/media/mmcblk0p1/Native Instruments/start_bimtools.sh"
   "/run/media/mmcblk0p1/Native Instruments/start_bimtools.sh"
   ```
5. Load **`BIMTOOLS AirplayIN`** or **`BIMTOOLS BluetoothIN`** on a Sound, connect from your phone/Mac, and sample from **Sampling → Source: Internal**.

### Optional: Auto-Start on Every Reboot (Custom Resources Users)
Because NativeOS mounts `/` read-only, if you have **Custom Resources** enabled you can add this line to your `Custom/<version>/Scripts/Maschine/MaschineMH1071/MaschineControllerMH1071.lua` so `start_bimtools.sh` launches automatically on boot:
```lua
os.execute('"/run/media/mmcblk0p1/Native Instruments/start_bimtools.sh" >/tmp/bimtools-boot.log 2>&1 &')
```

## Disclaimer

These tools are shared in the spirit of open-source software, provided **"as is"** without warranty of any kind. While everything here has been tested on a real Maschine+ standalone unit, every setup is different—please back up your SD card and projects before installing.

By downloading, installing, or using **BIMTOOLS**, you agree that the author is not responsible for any damage, data loss, crashes, audio issues, or hardware/software problems resulting from installation, modification, or misuse. Have fun, experiment safely, and enjoy!

## Licensing & Credits
See [LICENSE](LICENSE) and [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
