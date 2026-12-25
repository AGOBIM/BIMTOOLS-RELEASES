# BIMTOOLS Releases

Public binary releases for **BIMTOOLS** on **Native Instruments Maschine+** standalone.

## Latest Release: `BIMTOOLS Airplay` + `BIMTOOLS AirplayIN` (`v1.0.0`)

Download **`BIMTOOLS-Airplay-v1.0.0-maschine-plus.tar.gz`** from the [Releases](../../releases) tab.

### Included
- **`BIMTOOLS AirplayIN.vst3`** (vendor `BIMTOOLS`) — Headless VST3 instrument that reads live stereo PCM from `/tmp/airplay.pcm` with `Gain` (`0–200%`) and `Mute` controls, making AirPlay selectable as an **Internal** input source on the Maschine+ Sampling page.
- **`BIMTOOLS Airplay`** (`shairport-sync` binary + `shairport-sync.conf`) — Cross-compiled AirPlay receiver for Maschine+ NativeOS (Goldmont/x86_64, `glibc 2.35`), outputting live PCM to `/tmp/airplay.pcm`.
- **`LICENSE`** & **`THIRD-PARTY-NOTICES.txt`** (full open-source credits)

### Quick Install on Maschine+
1. Copy `BIMTOOLS AirplayIN.vst3` to `/run/media/mmcblk0p1/Native Instruments/VST/` and rescan **Custom VSTs**.
2. Copy the `BIMTOOLS Airplay` files (`shairport-sync` and `shairport-sync.conf`) to `/run/media/mmcblk0p1/Native Instruments/shairport-sync/`.
3. Start **`BIMTOOLS Airplay`**:
   ```bash
   chmod +x "/run/media/mmcblk0p1/Native Instruments/shairport-sync/shairport-sync"
   nohup "/run/media/mmcblk0p1/Native Instruments/shairport-sync/shairport-sync" \
     -c "/run/media/mmcblk0p1/Native Instruments/shairport-sync/shairport-sync.conf" \
     >/tmp/shairport-sync.log 2>&1 &
   ```
4. Load **`BIMTOOLS AirplayIN`** on a Sound, AirPlay to **`BIMTOOLS Airplay`**, and sample it from **Sampling → Source: Internal**.

## Licensing & Credits
See [LICENSE](LICENSE) and [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
