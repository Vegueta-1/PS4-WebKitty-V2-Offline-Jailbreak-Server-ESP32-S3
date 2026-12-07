<img width="1536" height="460" alt="Designer" src="https://github.com/user-attachments/assets/f751259a-0f2b-4e09-819f-bd6064847c2d" />


---

PS4 WebKitty V2 — Offline Jailbreak Server for ESP32-S3

Ported by Vegueta1 · Based on ArabPixel/WebKitty

A portable, fully offline PS4 jailbreak host that runs on an ESP32-S3 board. It creates its own Wi-Fi access point, serves the WebKitty exploit chain directly to your console, and requires no PC or internet connection after flashing.

The entire WebKitty project data is compressed to fit the 16 MB flash—nothing is removed or stripped. The ESP32-S3 port is fully functional and feature-equivalent to the original WebKitty project.

Special thanks to the original creator for their work on this project.

---

Features

· Offline PS4 jailbreak server — no internet connection required

· PS4 firmware support: 4.50–5.07 and 6.70–14.02

· Auto-detection of console type and firmware version

· Multiple WebKit exploits: PSFree, Bad Hoist, CSSFontFace, slopkit

· Kernel exploits: Lapse, Netctrl, Sleirsgoevy’s 6.7x

· Payload loader listening on port 9020

· GoldHEN support with HEN flavor selector and GoldHEN version selection

· Firmware-based caching — caches only what your firmware needs

· Themes, layouts, and multilingual support

· Fully compressed, nothing removed — complete WebKitty data set on 16 MB flash

---

Hardware Requirements

You need an ESP32-S3 board with 16 MB flash and 8 MB PSRAM.

Confirmed working boards

Board Status Notes

ESP32-S3 DevKitC-1 N16R8 ✅ Recommended Safest alternative target

Waveshare ESP32-S3 N16R8 ✅ Same memory config

WeAct Studio ESP32-S3 N16R8 ✅ Runs like WROOM-1

LilyGO T-Display S3 (16/8) ✅ Display remains unused

ESP32-S3-WROOM-1 N16R8 ✅ Primary target


---

Installation

There are two ways to install the port.

Option 1 — Web Flasher (easiest)

No desktop tool required. The web flasher hosts an always-updated bin and works in Chrome or Edge with Web Serial support.

1. Connect your ESP32-S3 board via USB.

2. Open the web flasher:
      https://vegueta-1.github.io/PS4-WebKitty-V2-Offline-Jailbreak-Server-ESP32-S3/

3. Flash the latest firmware directly from the browser.

Option 2 — Image Bin Maker (advanced / customizable)

The Image Bin Maker (WebKittyServerESP32S3.exe) automates the full build and flash process:

· Downloads the latest WebKitty firmware from the ArabPixel repository

· Lets you edit the Wi-Fi SSID and password

· Builds the LittleFS image

· Compiles with Arduino CLI

· Generates bootloader, application, LittleFS, and full-flash BIN files

· Flashes the ESP32-S3

· Includes BIN validation tools and SHA-256 verification

Download: WebKittyServerESP32S3.exe (MEGA)

https://mega.nz/file/SgIygKRY#yy-O7-RrJrXM7nD_DMfyPW3wBRm64E-Sh6-yFR1Novc

SHA-256:
dfac47a2db7a0b170e3b50a86b25a8810e7b96c144815e2588712516e2d113a5

⚠️ Beta release. Read the included guide before reporting issues.

---

PS4 Setup

After flashing the ESP32-S3:

1. On the PS4: Settings → Network → Set Up Internet Connection → Use Wi-Fi → Custom

2. Connect to the ESP32-S3 access point: Exploit-PS4

3. Password: password

4. IP Address Settings: Automatic

5. DHCP Host Name: Do Not Specify

6. DNS Settings: Automatic

7. MTU Settings: Automatic

8. Proxy Server: Do Not Use

9. Run Test Connection

10. Do NOT open the Internet Browser

11. Go to Settings → User’s Guide / Helpful Info → User Guide

The User Guide loads the WebKitty interface from the ESP32-S3.

---

Wi-Fi Configuration

The default SSID and password are preconfigured, but you can change them:

· Web Flasher route: uses the prebuilt bin as-is.

· Image Bin Maker route: edit the SSID and password directly in the tool before building the image.

---

Supported PS4 Firmware

The table in the repository indicates which firmware versions have a tested and functional exploit chain.

Current support: 4.50–5.07 and 6.70–14.02.

---


Credits & License

· Original WebKitty project: ArabPixel/WebKitty — still online

· ESP32-S3 port: Vegueta1

· License: AGPL-3.0-or-later (see LICENSE)

· Anonymous contributors are credited collectively as “anonymous.”

---

Links

· Web Flasher: https://vegueta-1.github.io/PS4-WebKitty-V2-Offline-Jailbreak-Server-ESP32-S3/


· Original WebKitty: https://github.com/ArabPixel/WebKitty


· Video guide: https://youtu.be/-trfe6O2AJQ

---





 
