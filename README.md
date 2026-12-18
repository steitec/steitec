<a href="https://steitec.net"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/steitec/.github/main/brand/steitec-logo-on-dark.svg">
  <img height="40" alt="steitec" src="https://raw.githubusercontent.com/steitec/.github/main/brand/steitec-logo-on-light.svg">
</picture></a>

### Hi, I'm Ralf — test & automation engineer 👋

I spent 15 years repairing embedded PCs and writing the test software that
checked them. Today I build the things around that work, from the test bench
to the server:

- **Test automation** — Python instrument control over SCPI / serial / USB,
  production test sequences with limits and reports
- **Embedded Linux** — Raspberry Pi and panel-PC kiosk systems that boot into
  your app, recover on their own and keep themselves updated
- **Self-hosting** — Docker stacks with reverse proxy and TLS, fail2ban,
  backups, monitoring and push alerts
- **Web tools** — small FastAPI + React apps with a clear scope

#### Protocol & instrument simulators

Test SCADA, HMI, gateway and test-bench code without hardware. Every simulator
ships devices that behave like real ones (YAML profiles), fault injection at
runtime and a pytest plugin, is cross-checked against independent client
libraries and is on PyPI.

| Simulator | Protocol | Simulated devices | Links |
|---|---|---|---|
| [scpi-sim](https://github.com/steitec/scpi-sim) | SCPI over raw TCP, VXI-11, HiSLIP | 19 real lab instruments (R&S, Keysight, Agilent, Keithley, Siglent, Rigol, Tektronix) incl. oscilloscopes, wired into a bench | [PyPI](https://pypi.org/project/scpi-sim/) · [wiki](https://github.com/steitec/scpi-sim/wiki) · Docker · **[try it in your browser](https://scpi-sim.steitec.net)** |
| [modbus-sim](https://github.com/steitec/modbus-sim) | Modbus TCP, RTU over TCP, serial RTU | Eastron SDM630 meter, Omron E5CC controller, SunSpec PV inverter | [PyPI](https://pypi.org/project/modbus-sim/) · [wiki](https://github.com/steitec/modbus-sim/wiki) · Docker · **[try it in your browser](https://modbus-sim.steitec.net)** |
| [opcua-sim](https://github.com/steitec/opcua-sim) | OPC UA | S7-1500, TwinCAT, PLCnext, CODESYS, Omron NX, Leuze BCL 300 layouts; NE 107 health, alarms & conditions | [PyPI](https://pypi.org/project/opcua-sim/) · [wiki](https://github.com/steitec/opcua-sim/wiki) · Docker · **[try it in your browser](https://opcua-sim.steitec.net)** |
| [enip-sim](https://github.com/steitec/enip-sim) | EtherNet/IP (CIP) explicit + implicit Class 1 I/O | AC drive, I/O block, generic adapter | [PyPI](https://pypi.org/project/enip-sim/) · [wiki](https://github.com/steitec/enip-sim/wiki) · Docker |
| [canopen-sim](https://github.com/steitec/canopen-sim) | CANopen on SocketCAN/vcan | Servo drive (CiA 402), CiA 401 I/O module, CiA 406 encoder; EDS export | [PyPI](https://pypi.org/project/canopen-sim/) · [wiki](https://github.com/steitec/canopen-sim/wiki) |
| [hart-sim](https://github.com/steitec/hart-sim) | HART-IP over TCP/UDP | Pressure and temperature transmitter, 4-20 mA with NAMUR NE 43, burst mode | [PyPI](https://pypi.org/project/hart-sim/) · [wiki](https://github.com/steitec/hart-sim/wiki) · Docker |

#### Test tools

| Project | What it does |
|---|---|
| [bench-automation](https://github.com/steitec/bench-automation) | End-of-line test station for an embedded PC: simulated SCPI instruments, power-on capture on the scope, boot check against a golden log, HTML report and a printable test protocol per unit · [wiki](https://github.com/steitec/bench-automation/wiki) |
| [boot-log-diff](https://github.com/steitec/boot-log-diff) | Compares a serial boot log with a golden log, ignores boot-to-boot noise, names known faults with a repair diagnosis; JUnit/HTML for CI · [PyPI](https://pypi.org/project/boot-log-diff/) |
| [interface-test-kit](https://github.com/steitec/interface-test-kit) | Guided on-device interface test: serial incl. handshake lines, USB sticks, Ethernet, CAN; one YAML profile per variant · [PyPI](https://pypi.org/project/interface-test-kit/) |
| [test-protocol](https://github.com/steitec/test-protocol) | Turns raw results (JSON, JUnit, CSV) into a printable HTML/PDF test protocol with limits, verdict, input hashes and signature boxes · [PyPI](https://pypi.org/project/test-protocol/) |
| [scpi-replay](https://github.com/steitec/scpi-replay) | Records SCPI traffic to a real instrument, replays it as a stand-in for CI or as a regression check · [PyPI](https://pypi.org/project/scpi-replay/) |

#### LilyGO T-Deck firmware

Firmware for the LilyGO T-Deck handheld (ESP32-S3). T-Boot keeps several
firmwares on the device at once; T-64, t-NES and T-SSH run standalone or as a
T-Boot slot. T-Linux replaces the whole flash.

| Project | What it does | Links |
|---|---|---|
| [T-Boot](https://github.com/steitec/t-boot) | Mini-OS / multi-firmware launcher: LVGL menu, OTA slots, online catalog; official firmware images run unmodified | **[web flasher](https://steitec.github.io/t-boot/)** · [wiki](https://github.com/steitec/t-boot/wiki) |
| [T-Linux](https://github.com/steitec/t-linux) | Native Linux 7.2 without an emulator, with display, keyboard, trackball, touch, WiFi, SSH, Bash and MicroPython; built on [Linux-on-esp32-S3](https://github.com/paulneja/Linux-on-esp32-S3) by paulneja | **[web flasher](https://steitec.github.io/t-linux/)** · [wiki](https://github.com/steitec/t-linux/wiki) |
| [T-64](https://github.com/steitec/t-64) | C64 emulator (port of T-HMI-C64): keyboard, trackball joystick, .d64 games from SD, sound | **[web flasher](https://steitec.github.io/t-64/)** · [wiki](https://github.com/steitec/t-64/wiki) |
| [t-NES](https://github.com/steitec/t-nes) | NES emulator (nofrendo core): keyboard as gamepad (needs T-Keyboard), .nes games from SD, save states, sound | **[web flasher](https://steitec.github.io/t-nes/)** · [wiki](https://github.com/steitec/t-nes/wiki) |
| [T-SSH](https://github.com/steitec/t-ssh) | SSH terminal: connection list with favorites, special key bar, xterm-256color | [wiki](https://github.com/steitec/t-ssh/wiki) |
| [T-Keyboard](https://github.com/steitec/t-keyboard) | Backward-compatible firmware for the T-Deck keyboard (ESP32-C3): backlight sleep/wake commands, key press/release events | [wiki](https://github.com/steitec/t-keyboard/wiki) |

#### Other

- [kiosk-kit](https://github.com/steitec/kiosk-kit) — unattended touch kiosk for Debian/GNOME (touch-wake, update-proof Chromium, Wayland touch calibration)
- [vaultwarden-for-android](https://github.com/steitec/vaultwarden-for-android) — Firefox for Android add-on for self-hosted Vaultwarden · **[on addons.mozilla.org](https://addons.mozilla.org/firefox/addon/vaultwarden-for-android/)**

**Stack:** Python · PyVISA · pyserial · pytest · Linux · systemd · Docker ·
FastAPI · React · TypeScript · C++ · ESP32 · LVGL

📫 Available for freelance work — remote, fixed-price where possible:
[steitec.net](https://steitec.net) · [hello@steitec.net](mailto:hello@steitec.net)
