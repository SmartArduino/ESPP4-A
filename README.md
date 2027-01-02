中文 | [English](README_EN.md)

# ESPP4-A

ESPP4-A 是基于乐鑫 **ESP32-P4** 的模组。ESP32-P4 本身没有无线功能，模组内置无线芯片，提供 **WiFi（2.4 / 5 GHz）+ BLE**。
应用使用 ESP-IDF 标准的 `esp_wifi`、`esp_netif` 和 NimBLE 接口，写法与 ESP32 片上 WiFi 相同。

本仓库包含模组和开发板资料、开发环境搭建教程，以及各外设的例程。每个例程的 README 就是该外设的使用说明。

<p align="center"><img src="docs/images/devkit-zh.jpg" width="640" alt="ESP32-P4 DevKit 整套硬件：搭载 ESPP4-A 模组的开发板、5 寸触摸屏、400 万像素摄像头、喇叭接口和麦克风"></p>

**资料站 [p4a.doit.am](https://p4a.doit.am)**：网页烧录、接线图和上手教程、引脚表、原理图和 PCB 源文件、3D 打印外壳。

## 购买

- 国内：[淘宝](https://item.taobao.com/item.htm?id=1095988190697)
- 海外：[Doiting 商城](https://www.doiting.com/product/esp32-p4-development-board-with-espp4-a-module-dual-core-risc-v-dual-band-wi-fi-6-bluetooth-5-4-mipi/)

## 硬件一览

5 寸触摸屏（480 × 854）、400 万像素摄像头、喇叭接口（板载功放）、板载麦克风、TF 卡座、两个 Type-C 和 2 × 25 排针孔，接在一块 45 × 75 mm 的板子上，
对应的驱动和例程都在本仓库。

<p align="center"><img src="docs/images/interfaces-zh.jpg" width="640" alt="开发板接口图：TF 卡座、摄像头接口、USB-OTG、UART、屏幕接口、EN / BOOT 按键、天线座、ESPP4-A 模组、排针孔、喇叭座、板载麦克风"></p>

GPIO 分配和尺寸见 [开发板介绍](docs/02_开发板介绍.md)，模组引脚和封装见 [模组介绍](docs/01_模组介绍.md)。

## 快速开始

```sh
source ~/esp/esp-idf/export.sh      # 换成你的 ESP-IDF 路径，要求 v5.5 及以上
cd components/p4_wireless/examples/wifi_cmd
idf.py set-target esp32p4
idf.py -p /dev/ttyUSB0 flash monitor
```

启动后在 `wifi>` 提示符下输入 `sta "WiFi名称" "密码"`，串口输出 `got ip:` 即表示模组和 WiFi 工作正常。第一次使用 ESP-IDF 请先看 [开发环境搭建](docs/03_开发环境搭建.md)。

## 方案优势

ESP32-P4 常见的联网方案是外挂一颗 ESP32-C5 / C6，通过 [ESP-Hosted](https://github.com/espressif/esp-hosted-mcu) 提供 WiFi / BLE。与之相比：

- **单模组**：P4 与无线芯片在模组内部通过 SDIO 连接，PCB 上不需要第二颗芯片，也不需要布 SDIO、复位、唤醒等走线。
- **一份固件**：无线固件存放在 P4 的 Flash 中，`esp_wifi_init()` 时由驱动加载；不需要单独烧录，OTA 时随应用一起更新。
- **吞吐更高**（5 GHz，SDIO 4 线 40 MHz，单位 Mbit/s）：

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/wifi-throughput-dark.svg">
  <img src="docs/images/wifi-throughput-light.svg" width="720" alt="5 GHz WiFi 吞吐对比（Mbit/s）：TCP 上行 ESPP4-A 42.7 / P4+C5 23；TCP 下行 40.1 / 32；UDP 上行 76.0 / 67；UDP 下行 85.4 / 68">
</picture>

ESPP4-A 数据为 `wifi_cmd` 例程 + iperf 2 实测，PC 有线连接路由器；ESP32-P4 + ESP32-C5 数据取自乐鑫 ESP-Hosted 官方公布的[性能数据](https://github.com/espressif/esp-hosted-mcu/blob/main/docs/design/performance.md)。两组数据的路由器和信道环境不同，适合比较量级。完整表格见 [01_模组介绍](docs/01_模组介绍.md)。

## 运行 PXA 应用系统

这块开发板可以运行 [PXA](https://github.com/SmartArduino/pxa-workspace)：带桌面、应用商城和可独立安装的应用。

<p align="center"><img src="https://raw.githubusercontent.com/SmartArduino/pxa-workspace/master/docs/images/pxa-store-install-espp4-a.gif" width="240" alt="ESPP4-A 开发板真机：从桌面打开商城，安装天气应用，首次联网时确认权限"></p>

- **网页烧录**：USB 连接电脑后打开 [pxa.doit.am/flash](https://pxa.doit.am/flash)，设备列表里有 ESPP4-A。
- **固件与板级说明**：[pxa-workspace 最新发行版](https://github.com/SmartArduino/pxa-workspace/releases/latest) · [espp4-a 板级说明](https://github.com/SmartArduino/pxa-workspace/blob/master/firmware/boards/espp4-a/README.md)
- **应用与游戏**：源码在 [pxa-apps](https://github.com/SmartArduino/pxa-apps)，在线商城 [app.doit.am](https://app.doit.am)

## 基于这块板子的开源项目

可以直接编译烧录的完整项目，也可以当作自己产品的起点。各项目的截图和用法见 [p4a.doit.am/apps](https://p4a.doit.am/apps/)，其中 11 个可以[在浏览器里烧录](https://p4a.doit.am/flash/)（测试版，还没有用真实开发板验证过）。

| 项目 | 做什么 | 用到的硬件 |
| --- | --- | --- |
| [xiaozhi-esp32-p4-a](https://github.com/SmartArduino/xiaozhi-esp32-p4-a) | 小智 AI 语音助手移植：大屏对话、拍照识别 | 屏幕、音频、摄像头、Wi-Fi |
| [esp32-p4-live-voice](https://github.com/SmartArduino/esp32-p4-live-voice) | 用 OpenAI Live API 实时语音和画面对话，可以随时打断；Wi-Fi 和 API Key 在[网页](https://dohome.doit.am/p4live/)上用蓝牙配置（非官方） | 屏幕、音频、摄像头、双频 Wi-Fi、BLE |
| [esp32-p4-ai-quota](https://github.com/SmartArduino/esp32-p4-ai-quota) | AI 额度看板，通过电脑助手查看 Codex、Claude Code 剩余额度和 Gemini API 请求量估算。固件已编译通过，尚未上板验证。[下载固件与助手](https://github.com/SmartArduino/esp32-p4-ai-quota/releases/tag/v1.0.0) | 屏幕、Wi-Fi |
| [esp32-p4-mijia-panel](https://github.com/SmartArduino/esp32-p4-mijia-panel) | 米家中控屏：米家 App 扫码登录，在屏幕上控制灯、插座、空调和场景，不需要电脑（非官方） | 屏幕、Wi-Fi |
| [esp32-p4-matter-panel](https://github.com/SmartArduino/esp32-p4-matter-panel) | Matter 中控屏：用板上的摄像头扫码添加设备，在局域网内控制灯、插座、窗帘、空调、门锁和传感器，不需要手机 App 和云账号。没有 Thread 无线。固件已编译通过，尚未上板验证。[下载固件](https://github.com/SmartArduino/esp32-p4-matter-panel/releases/tag/v0.1.0) | 屏幕、摄像头、双频 Wi-Fi、BLE |
| [esp32-p4-bambu-panel](https://github.com/SmartArduino/esp32-p4-bambu-panel) | 拓竹无线屏，支持多机监控、AMS、拓竹云授权控制、私有 VPN 外网上传打印及 X2D 连续视频预览。控制权限取决于打印机固件。非官方测试版，尚未上板。[下载固件](https://github.com/SmartArduino/esp32-p4-bambu-panel/releases/tag/v0.3.0) | 5 英寸触摸屏、双频 Wi-Fi |
| [esp32-p4-music-player](https://github.com/SmartArduino/esp32-p4-music-player) | 触摸屏音乐终端：TF 卡本地播放（封面、滚动歌词）、网络电台、AirPlay 音箱，以及 Spotify 和 iPhone 的遥控屏 | 屏幕、音频、TF 卡、双频 Wi-Fi、BLE |
| [esp32-p4-cast](https://github.com/SmartArduino/esp32-p4-cast) | 无线投屏接收器：安卓手机镜像（配合第三方 App PureCast Sender）、浏览器共享电脑屏幕、手机照片、AirPlay 和 DLNA 音乐。固件已编译通过，尚未上板验证。[下载固件](https://github.com/SmartArduino/esp32-p4-cast/releases/tag/v0.1.0) | 屏幕、音频、双频 Wi-Fi |
| [esp32-p4-home-hub](https://github.com/SmartArduino/esp32-p4-home-hub) | 智能家居中枢：内置 MQTT 服务器，兼容 Home Assistant 自动发现，带自动化，不需要树莓派 | 屏幕、Wi-Fi |
| [esp32-p4-ha-panel](https://github.com/SmartArduino/esp32-p4-ha-panel) | Home Assistant 触摸中控屏，摄像头以 MJPEG 推流到 Home Assistant | 屏幕、摄像头、Wi-Fi |
| [esp32-p4-airscope](https://github.com/SmartArduino/esp32-p4-airscope) | 双频 Wi-Fi 分析仪 + BLE 扫描：2.4 GHz 和 5 GHz 信道占用一屏看清 | 屏幕、Wi-Fi、BLE |
| [esp32-p4-airscope-pro](https://github.com/SmartArduino/esp32-p4-airscope-pro) | Wi-Fi 空口分析仪和抓包器：每个信道有多忙、是谁在占用，还能把数据帧录到 TF 卡，用 Wireshark 打开 | 屏幕、双频 Wi-Fi、TF 卡 |
| [tessera-deck（P4-A 移植）](https://github.com/SmartArduino/tessera-deck/tree/espp4-a) | 电脑的触摸快捷键面板：一键执行快捷键和程序，显示电脑状态、调音量，还能在屏幕上批准 Claude Code 的操作请求；USB 连接，配套 Windows / Linux 电脑端程序 | 屏幕、USB 串口 |
| [esp32-usb-to-airprint（P4-A 移植）](https://github.com/SmartArduino/esp32-usb-to-airprint/tree/espp4-a) | 让 USB 打印机支持无线打印：iPhone、安卓手机和电脑直接选中就能打，佳能一体机还能扫描；屏幕用中文或英文显示打印机和任务状态。只支持项目列表里的型号。[下载固件](https://github.com/SmartArduino/esp32-usb-to-airprint/releases/tag/espp4a-v0.2.0) | 屏幕、USB-OTG、TF 卡、双频 Wi-Fi |
| [esp32flight（P4-A 移植）](https://github.com/SmartArduino/esp32flight/tree/espp4-a) | 桌面航班雷达：附近飞机的航线、机型、高度和速度，地图、统计和复古雷达视图。免费数据源只限个人非商业使用，中国大陆覆盖较少。[下载固件](https://github.com/SmartArduino/esp32flight/releases/tag/espp4a-v0.4.10) | 屏幕、双频 Wi-Fi |
| [draftling（P4-A 移植）](https://github.com/SmartArduino/draftling/tree/espp4-a) | 专心写作机：接 USB 或蓝牙 BLE 键盘写 Markdown，支持拼音输入，文件存在 TF 卡，可以用浏览器管理或 Git 同步。[下载固件](https://github.com/SmartArduino/draftling/releases/tag/espp4a-v1.0.38) | 屏幕、TF 卡、USB-OTG、BLE |
| [tiny386（P4-A 移植）](https://github.com/SmartArduino/tiny386/tree/espp4-a/esp/espp4a) | 一台 386 电脑：画面和键盘都在触摸屏上，自带 FreeDOS，不用插卡；可以联网，也可以从 TF 卡启动自己的系统。[下载固件](https://github.com/SmartArduino/tiny386/releases/tag/espp4a-v0.1.0) | 屏幕、音频、TF 卡、Wi-Fi |
| [esp32p4（社区项目）](https://github.com/CodeWenjiu/esp32p4) | 不用 ESP-IDF 的裸机 Rust 固件（esp-hal、Embassy、Slint 界面）：系统概览、8 步 × 4 轨触摸视觉音序器、Wi-Fi 扫描和联网，附带显示、数学性能等示例。需要芯片版本 v3.0 以上，在 Linux + Nix 环境编译 | 屏幕、2.4 GHz Wi-Fi |

live-voice、music-player、mijia-panel、home-hub、ha-panel 和 airscope 是首个版本，已编译通过，上板测试进行中，各仓库 README 顶部有当前状态。

tessera-deck 移植自 [catorendal-a11y/tessera-deck](https://github.com/catorendal-a11y/tessera-deck)（MIT），代码在 `espp4-a` 分支，已编译通过，还没有上板测试。编译和接线见 [P4-A 说明](https://github.com/SmartArduino/tessera-deck/blob/espp4-a/docs/ESPP4-A.md)（英文），并已向原项目提交[合并请求](https://github.com/catorendal-a11y/tessera-deck/pull/87)。

esp32-usb-to-airprint、esp32flight、draftling 和 tiny386 分别移植自 [ngxson/esp32-usb-to-airprint](https://github.com/ngxson/esp32-usb-to-airprint)（MIT）、[theqkash/esp32flight](https://github.com/theqkash/esp32flight)（MIT）、[clackups/draftling](https://github.com/clackups/draftling)（MIT）和 [hchunhui/tiny386](https://github.com/hchunhui/tiny386)（BSD-3-Clause），代码都在各自的 `espp4-a` 分支，有中文说明和可以直接烧录的固件包。这四个项目和 airscope-pro 都已编译通过，还没有上板测试。

esp32p4 由社区开发者 [CodeWenjiu](https://github.com/CodeWenjiu) 开发和维护，README 里有作者在 ESP32-P4 v3.2 芯片上的实测记录。它的仓库根目录目前没有许可证文件，复制或再分发代码前请先联系作者。烧录会替换板上原有固件，首次部署还可能重写引导程序和分区表，请先按它的说明核对芯片版本并备份。

另一个 ESP32-P4 项目:[esp32-p4-wifi-csi](https://github.com/SmartArduino/esp32-p4-wifi-csi) 用 5 GHz Wi-Fi CSI 做无摄像头的人体活动识别(行走、坐姿、跌倒),推理在 ESP32-P4 上本地运行。它目前基于乐鑫 ESP32-P4 Function EV Board,不是本开发板。

想看 ESP32-P4 上别人都在做什么：[awesome-esp32-p4](https://github.com/SmartArduino/awesome-esp32-p4) 收录了 130 多个开源项目。

## 文档

| 文档 | 内容 |
| --- | --- |
| [01_模组介绍](docs/01_模组介绍.md) | 规格、方案优势（集成度、吞吐对比）、引脚定义、模组内部占用的引脚 |
| [02_开发板介绍](docs/02_开发板介绍.md) | DevKit v1.1 板载外设与 GPIO 分配 |
| [03_开发环境搭建](docs/03_开发环境搭建.md) | 安装 ESP-IDF、编译、烧录、看日志 |
| [04_常见问题](docs/04_常见问题.md) | 常见问题汇总 |
| [hardware/](hardware/) | 开发板原理图 |

## 例程

| 例程 | 功能 | 依赖 |
| --- | --- | --- |
| [wifi_cmd](components/p4_wireless/examples/wifi_cmd/) | 串口命令行：扫描、连接、SoftAP、ping、iperf | p4_wireless、iperf |
| [blufi](components/p4_wireless/examples/blufi/) | 手机通过 BLE 给板子配网 | p4_wireless |
| [lcd_lvgl](examples/lcd_lvgl/) | 4.96 寸 MIPI-DSI 屏 + 触摸，运行 LVGL widgets demo | 板级定义、LVGL |
| [camera](examples/camera/) | GC4023 摄像头 1080P 实时预览到屏幕 | 板级定义、esp_video |
| [audio](examples/audio/) | 播放提示音，并把麦克风声音实时回放到喇叭 | 板级定义、esp_codec_dev |
| [sdcard](examples/sdcard/) | 挂载 TF 卡，读写文件并列出目录 | 板级定义 |
| [usb_msc](examples/usb_msc/) | USB 主机读写 U 盘，测试读写速度 | usb_host_msc |
| [webrtc](examples/webrtc/) | 浏览器直连板子：摄像头视频 + 双向语音 | p4_wireless、板级定义、esp-webrtc-solution |

外部依赖由 ESP-IDF 组件管理器在首次编译时自动下载，需要联网。

## 组件

| 组件 | 内容 |
| --- | --- |
| [p4_wireless](components/p4_wireless/) | 模组 WiFi / BLE 组件（预编译） |
| [espp4_a_boards](components/espp4_a_boards/) | 开发板的 esp_board_manager 板级定义（屏、触摸、摄像头、音频、TF 卡） |
| [gc4023](components/gc4023/) | GC4023 摄像头的 esp_cam_sensor 驱动 |

## 已验证环境

- 开发板：ESP32-P4 DevKit v1.1
- ESP-IDF v5.5.3（全部例程）；WiFi / BLE 例程另在 v6.0.1 验证

## 许可证

本仓库采用 [Apache License 2.0](LICENSE)，例外和第三方内容见 [NOTICE](NOTICE)。
其中 `components/p4_wireless` 预编译库为专有软件，可免费使用和随产品再分发，仅限在 ESPP4-A 模组上使用，详见 [其许可协议](components/p4_wireless/LICENSE)。
