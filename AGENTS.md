# AGENTS.md

## Cursor Cloud specific instructions

This repo is **ESP32 Arduino firmware** (a DCF77 time-signal transmitter), not a
server/web app. The `.ino` sketch lives in `DFC77_ESP32/` and targets the
**Seeed XIAO ESP32-C3** board. Development means compiling the sketch to a
flashable image; there is no service to "serve".

### Toolchain (installed by the update script)
- `arduino-cli` (in `~/bin`, added to `PATH` via `~/.bashrc`).
- ESP32 Arduino core `esp32:esp32` (board manager URL is configured by the update script).
- No external Arduino libraries are required. The sketch uses only the C standard
  `<time.h>` (for `struct tm`) plus the core `WiFi`/`Ticker` libraries. (Historically
  it included `<Time.h>` from the external `Time` library, which forced pinning an
  obsolete version; that dependency has been removed.)

### Build / lint / run
- Compile (this is the build + effective lint for the sketch):
  `arduino-cli compile --fqbn esp32:esp32:XIAO_ESP32C3 DFC77_ESP32`
- Add `--export-binaries` to emit flashable `.bin` files under
  `DFC77_ESP32/build/esp32.esp32.XIAO_ESP32C3/`.
- `credentials.h` is **gitignored** and required to compile (it defines `ssid` and
  `password`). The update script writes a placeholder if it is missing. Put real
  WiFi credentials there before flashing to real hardware.

### Running the firmware (hardware-only)
- Flashing/running requires a physical XIAO ESP32-C3 (plus a real WiFi network for
  NTP and the antenna wiring). A headless cloud VM has **no board connected**
  (`arduino-cli board list` shows none), so the firmware cannot be flashed or run
  here — a successful compile producing binaries is the achievable end-to-end proof.
- Note in the source: DCF77 carrier generation via `ledc` may not work on the
  ESP32-C3 due to the missing high-speed LEDC mode (see the warning comment in
  `DFC77_ESP32/DFC77_ESP32.ino`). This is a hardware runtime caveat, not a build issue.
