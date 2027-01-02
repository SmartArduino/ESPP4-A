[中文](README.md) | English

# ESPP4-A

ESPP4-A is a module based on Espressif **ESP32-P4**. ESP32-P4 has no radio of its own, so the module integrates a wireless chip that provides **WiFi (2.4 / 5 GHz) + BLE**.
Applications use the standard ESP-IDF `esp_wifi`, `esp_netif` and NimBLE APIs, the same way as on-chip WiFi on other ESP32 chips.

This repository contains module and board documentation, a setup guide, and examples for each peripheral. Each example's README explains how to use that peripheral.

<p align="center"><img src="docs/images/devkit-en.jpg" width="640" alt="The ESP32-P4 DevKit: board with the ESPP4-A module, 5-inch touch screen, 4 MP camera, speaker connector and microphone"></p>

**Resource site: [p4a.doit.am](https://p4a.doit.am/en/)**. Browser flashing, wiring and tutorials, pin table, schematic and PCB sources, and a 3D-printed case.

## Where to Buy

- International: [Doiting store](https://www.doiting.com/product/esp32-p4-development-board-with-espp4-a-module-dual-core-risc-v-dual-band-wi-fi-6-bluetooth-5-4-mipi/)
- Mainland China: [Taobao](https://item.taobao.com/item.htm?id=1095988190697)

## Hardware

A 5-inch touch screen (480 × 854), a 4 MP camera, a speaker connector with its amplifier, a microphone, a TF card slot, two USB-C ports and a 2 × 25 header,
on a board of 45 × 75 mm. This repository has the drivers and an example for each of them.

<p align="center"><img src="docs/images/interfaces-en.jpg" width="640" alt="Connectors of the board: TF card, camera, USB OTG, UART, screen, EN and BOOT buttons, antenna, ESPP4-A module, header, speaker, microphone"></p>

<details>
<summary>The ESPP4-A module: pins and dimensions</summary>

25 × 25 × 3 mm, 72 castellated pads, 49 programmable IOs.

<p align="center"><img src="docs/images/module.jpg" width="260" alt="Front of the ESPP4-A module"> <img src="docs/images/module-size.png" width="300" alt="Dimensions of the ESPP4-A module in mm"></p>
<p align="center"><img src="docs/images/module-pins.png" width="560" alt="Pinout of the ESPP4-A module, top view"></p>

</details>

## Quick Start

```sh
source ~/esp/esp-idf/export.sh      # your ESP-IDF path, v5.5 or later
cd components/p4_wireless/examples/wifi_cmd
idf.py set-target esp32p4
idf.py -p /dev/ttyUSB0 flash monitor
```

At the `wifi>` prompt, type `sta "your-ssid" "your-password"`. When the log shows `got ip:`, the module and WiFi are working. New to ESP-IDF? See the [setup guide](docs/03_开发环境搭建.md) (Chinese).

## Why ESPP4-A

Compared with the common ESP32-P4 + ESP32-C5 / C6 ([ESP-Hosted](https://github.com/espressif/esp-hosted-mcu)) two-chip design:

- **One module**: ESP32-P4 and the wireless chip are connected by SDIO inside the module. No second chip on your PCB and no SDIO / reset / wake-up routing.
- **One firmware**: the wireless firmware is stored in the ESP32-P4 flash and loaded by the driver in `esp_wifi_init()`. Nothing to flash on the wireless chip separately, and it is updated together with your application by OTA.
- **Higher throughput** (5 GHz, SDIO 4-bit 40 MHz, Mbit/s):

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/wifi-throughput-dark.svg">
  <img src="docs/images/wifi-throughput-light.svg" width="720" alt="Wi-Fi throughput at 5 GHz in Mbit/s: TCP TX ESPP4-A 42.7 vs ESP32-P4 + ESP32-C5 23; TCP RX 40.1 vs 32; UDP TX 76.0 vs 67; UDP RX 85.4 vs 68">
</picture>

| Direction            |        ESPP4-A | ESP32-P4 + ESP32-C5 |
| -------------------- | -------------: | ------------------: |
| TCP TX (board → PC) | **42.7** |                  23 |
| TCP RX (PC → board) | **40.1** |                  32 |
| UDP TX (board → PC) | **76.0** |                  67 |
| UDP RX (PC → board) | **85.4** |                  68 |

ESPP4-A numbers were measured with the `wifi_cmd` example and iperf 2, with the PC wired to the router. ESP32-P4 + ESP32-C5 numbers are Espressif's published [ESP-Hosted results](https://github.com/espressif/esp-hosted-mcu/blob/main/docs/design/performance.md). The two were measured with different routers and RF environments, so compare them as orders of magnitude.

## Run PXA on the board

The dev board runs [PXA](https://github.com/SmartArduino/pxa-workspace/blob/master/README.en.md): a desktop, an on-device app store and apps that install independently of the firmware.

<p align="center"><img src="https://raw.githubusercontent.com/SmartArduino/pxa-workspace/master/docs/images/pxa-store-install-espp4-a.gif" width="240" alt="ESPP4-A dev board: opening the Store from the desktop, installing the Weather app and confirming its network permission"></p>

- **Flash from the browser**: connect the board over USB and open [pxa.doit.am/flash](https://pxa.doit.am/flash) (page in Chinese); ESPP4-A is in the device list.
- **Firmware and board guide**: [latest pxa-workspace release](https://github.com/SmartArduino/pxa-workspace/releases/latest) · [espp4-a board guide](https://github.com/SmartArduino/pxa-workspace/blob/master/firmware/boards/espp4-a/README.md) (Chinese)
- **Apps and games**: sources in [pxa-apps](https://github.com/SmartArduino/pxa-apps/blob/main/README.en.md), online store at [app.doit.am](https://app.doit.am)

## Open-source projects for this board

Complete projects you can build and flash, or use as a starting point for your own product. Screenshots and first steps are on [p4a.doit.am/en/apps](https://p4a.doit.am/en/apps/). Eleven of them can be [flashed from the browser](https://p4a.doit.am/en/flash/) (beta, not yet verified with a real board).

| Project | What it does | Hardware used |
| --- | --- | --- |
| [xiaozhi-esp32-p4-a](https://github.com/SmartArduino/xiaozhi-esp32-p4-a) | Port of the XiaoZhi AI voice assistant: conversation on the large screen, photo recognition | Screen, audio, camera, Wi-Fi |
| [esp32-p4-live-voice](https://github.com/SmartArduino/esp32-p4-live-voice) | Live voice and video conversation with the OpenAI Live API that you can interrupt; Wi-Fi and API key are set over Bluetooth from a [web page](https://dohome.doit.am/p4live/) (unofficial) | Screen, audio, camera, dual-band Wi-Fi, BLE |
| [esp32-p4-ai-quota](https://github.com/SmartArduino/esp32-p4-ai-quota) | AI quota dashboard for Codex and Claude Code, plus estimated Gemini API request counts. The firmware builds but has not been tested on the board. [Download firmware and PC companion](https://github.com/SmartArduino/esp32-p4-ai-quota/releases/tag/v1.0.0) | Screen, Wi-Fi |
| [esp32-p4-mijia-panel](https://github.com/SmartArduino/esp32-p4-mijia-panel) | Mi Home (Mijia) touch panel: QR login with the Mi Home app, then control lights, plugs, air conditioners and scenes; no PC needed (unofficial) | Screen, Wi-Fi |
| [esp32-p4-matter-panel](https://github.com/SmartArduino/esp32-p4-matter-panel) | Matter controller: scan a device's QR code with the camera, then control lights, plugs, blinds, climate, locks and sensors over the local network, without a phone app or cloud account. No Thread radio. The firmware builds but has not been tested on the board. [Download firmware](https://github.com/SmartArduino/esp32-p4-matter-panel/releases/tag/v0.1.0) | Screen, camera, dual-band Wi-Fi, BLE |
| [esp32-p4-bambu-panel](https://github.com/SmartArduino/esp32-p4-bambu-panel) | Bambu Lab panel with multi-printer monitoring, AMS, cloud controls where authorized, off-site printing over a private VPN and continuous X2D preview. Unofficial prerelease, awaiting hardware testing. [Download firmware](https://github.com/SmartArduino/esp32-p4-bambu-panel/releases/tag/v0.3.0) | 5-inch touch screen, dual-band Wi-Fi |
| [esp32-p4-music-player](https://github.com/SmartArduino/esp32-p4-music-player) | Touch-screen music terminal: TF card playback with album art and synced lyrics, internet radio, AirPlay speaker, and a remote screen for Spotify and the iPhone | Screen, audio, TF card, dual-band Wi-Fi, BLE |
| [esp32-p4-cast](https://github.com/SmartArduino/esp32-p4-cast) | Wireless display: Android phone mirroring (with the third-party PureCast Sender app), a PC screen shared from the browser, photos from a phone, AirPlay and DLNA music. The firmware builds but has not been tested on the board. [Download firmware](https://github.com/SmartArduino/esp32-p4-cast/releases/tag/v0.1.0) | Screen, audio, dual-band Wi-Fi |
| [esp32-p4-home-hub](https://github.com/SmartArduino/esp32-p4-home-hub) | Smart-home hub: built-in MQTT broker, Home Assistant MQTT discovery, automations, no Raspberry Pi | Screen, Wi-Fi |
| [esp32-p4-ha-panel](https://github.com/SmartArduino/esp32-p4-ha-panel) | Home Assistant touch panel, with the camera streamed to Home Assistant as MJPEG | Screen, camera, Wi-Fi |
| [esp32-p4-airscope](https://github.com/SmartArduino/esp32-p4-airscope) | Dual-band Wi-Fi analyzer and BLE scanner: 2.4 GHz and 5 GHz channel occupancy on one screen | Screen, Wi-Fi, BLE |
| [esp32-p4-airscope-pro](https://github.com/SmartArduino/esp32-p4-airscope-pro) | Wi-Fi air-time analyzer and packet recorder: how busy every channel is, which devices use it, and captures on a TF card for Wireshark | Screen, dual-band Wi-Fi, TF card |
| [tessera-deck (P4-A port)](https://github.com/SmartArduino/tessera-deck/tree/espp4-a) | Touch macro panel for your PC: keys for shortcuts and programs, live PC readings, volume mixer, and answering Claude Code permission requests on the screen; connects over USB to a companion app for Windows and Linux | Screen, USB serial |
| [esp32-usb-to-airprint (P4-A port)](https://github.com/SmartArduino/esp32-usb-to-airprint/tree/espp4-a) | Makes a USB printer a wireless one: pick it on an iPhone, an Android phone or a computer and print. Canon all-in-ones can scan too. The screen shows the printer and the job in English or Chinese. Only the models in the project's list work. [Download firmware](https://github.com/SmartArduino/esp32-usb-to-airprint/releases/tag/espp4a-v0.2.0) | Screen, USB-OTG, TF card, dual-band Wi-Fi |
| [esp32flight (P4-A port)](https://github.com/SmartArduino/esp32flight/tree/espp4-a) | Desk flight radar: routes, types, heights and speeds of the aircraft around you, with map, statistics and retro radar views. The free data sources are for personal, non-commercial use. [Download firmware](https://github.com/SmartArduino/esp32flight/releases/tag/espp4a-v0.4.10) | Screen, dual-band Wi-Fi |
| [draftling (P4-A port)](https://github.com/SmartArduino/draftling/tree/espp4-a) | A distraction-free writing device: Markdown with a USB or Bluetooth LE keyboard, English and Chinese pinyin input, files on a TF card, managed from a browser or synced with Git. [Download firmware](https://github.com/SmartArduino/draftling/releases/tag/espp4a-v1.0.38) | Screen, TF card, USB-OTG, BLE |
| [tiny386 (P4-A port)](https://github.com/SmartArduino/tiny386/tree/espp4-a/esp/espp4a) | A 386 PC with the picture and the keyboard on the touch screen. FreeDOS is included, no card needed; it can go online, and start your own system from a TF card. [Download firmware](https://github.com/SmartArduino/tiny386/releases/tag/espp4a-v0.1.0) | Screen, audio, TF card, Wi-Fi |
| [esp32p4 (community project)](https://github.com/CodeWenjiu/esp32p4) | Bare-metal Rust firmware without ESP-IDF (esp-hal, Embassy, Slint UI): system overview, an 8-step, 4-track visual touch sequencer, Wi-Fi scan and connect, plus display and math benchmark examples. Needs chip revision v3.0 or later; builds on Linux with Nix. Documentation in Chinese | Screen, 2.4 GHz Wi-Fi |

live-voice, music-player, mijia-panel, home-hub, ha-panel and airscope are first versions: they build cleanly and on-board testing is in progress. Each README states its current status at the top.

tessera-deck is a port of [catorendal-a11y/tessera-deck](https://github.com/catorendal-a11y/tessera-deck) (MIT) on the `espp4-a` branch. It builds cleanly but has not been run on the board yet. See the [P4-A guide](https://github.com/SmartArduino/tessera-deck/blob/espp4-a/docs/ESPP4-A.md) for building and wiring. It has also been [submitted](https://github.com/catorendal-a11y/tessera-deck/pull/87) to the original project.

esp32-usb-to-airprint, esp32flight, draftling and tiny386 are ports of [ngxson/esp32-usb-to-airprint](https://github.com/ngxson/esp32-usb-to-airprint) (MIT), [theqkash/esp32flight](https://github.com/theqkash/esp32flight) (MIT), [clackups/draftling](https://github.com/clackups/draftling) (MIT) and [hchunhui/tiny386](https://github.com/hchunhui/tiny386) (BSD 3-Clause). The code is on the `espp4-a` branch of each, with a guide and a firmware package that is ready to flash. These four and airscope-pro build cleanly but have not been run on the board yet.

esp32p4 is developed and maintained by community developer [CodeWenjiu](https://github.com/CodeWenjiu), whose README records results measured on ESP32-P4 revision v3.2. The repository has no license file at its root yet, so ask the author before copying or redistributing the code. Flashing it replaces the firmware on the board, and a first-time install may also rewrite the bootloader and partition table: check the chip revision and back up first, as its guide describes.

Another ESP32-P4 project: [esp32-p4-wifi-csi](https://github.com/SmartArduino/esp32-p4-wifi-csi) recognizes human activity (walking, sitting, falling) from 5 GHz Wi-Fi CSI without a camera, with inference running on the ESP32-P4. It is currently built for the Espressif ESP32-P4 Function EV Board, not this board.

To see what others build on the ESP32-P4: [awesome-esp32-p4](https://github.com/SmartArduino/awesome-esp32-p4) lists 130+ open-source projects.

## Documentation (Chinese)

| Document                                  | Contents                                                      |
| ----------------------------------------- | ------------------------------------------------------------- |
| [01_模组介绍](docs/01_模组介绍.md)         | Module specs, advantages, pinout, pins used inside the module |
| [02_开发板介绍](docs/02_开发板介绍.md)     | DevKit v1.1 on-board peripherals and GPIO assignment          |
| [03_开发环境搭建](docs/03_开发环境搭建.md) | Install ESP-IDF, build, flash, monitor                        |
| [04_常见问题](docs/04_常见问题.md)         | FAQ                                                           |
| [hardware/](hardware/)                     | DevKit schematic                                              |

## Examples

| Example                                                          | Description                                                     | Depends on                                         |
| ---------------------------------------------------------------- | --------------------------------------------------------------- | -------------------------------------------------- |
| [wifi_cmd](components/p4_wireless/examples/wifi_cmd/README_EN.md) | Serial console: scan, connect, SoftAP, ping, iperf              | p4_wireless, iperf                                 |
| [blufi](components/p4_wireless/examples/blufi/README_EN.md)       | WiFi provisioning from a phone over BLE                         | p4_wireless                                        |
| [lcd_lvgl](examples/lcd_lvgl/)                                    | 4.96" MIPI-DSI display + touch running the LVGL widgets demo    | board definition, LVGL                             |
| [camera](examples/camera/)                                        | GC4023 camera 1080P live preview on the display                 | board definition, esp_video                        |
| [audio](examples/audio/)                                          | Play a tone, then loop the microphone back to the speaker       | board definition, esp_codec_dev                    |
| [sdcard](examples/sdcard/)                                        | Mount a TF card, read and write files, list the directory       | board definition                                   |
| [usb_msc](examples/usb_msc/)                                      | USB host reads and writes a USB flash drive, measures the speed | usb_host_msc                                       |
| [webrtc](examples/webrtc/)                                        | Browser-to-board WebRTC: camera video + two-way audio           | p4_wireless, board definition, esp-webrtc-solution |

External dependencies are downloaded by the ESP-IDF Component Manager on the first build, so an internet connection is required.

## Components

| Component                                         | Contents                                                                                   |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| [p4_wireless](components/p4_wireless/README_EN.md) | WiFi / BLE component for the module (prebuilt)                                             |
| [espp4_a_boards](components/espp4_a_boards/) | esp_board_manager board definition for the DevKit (display, touch, camera, audio, TF card) |
| [gc4023](components/gc4023/)                       | esp_cam_sensor driver for the GC4023 camera                                                |

## Tested With

- Board: ESP32-P4 DevKit v1.1
- ESP-IDF v5.5.3 (all examples); WiFi / BLE examples also on v6.0.1

## License

This repository is licensed under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for exceptions and third-party content.
The prebuilt `components/p4_wireless` library is proprietary: it is free to use and to redistribute with your products, on ESPP4-A modules only. See [its license](components/p4_wireless/LICENSE).
