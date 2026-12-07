<img width="1536" height="460" alt="Designer" src="https://github.com/user-attachments/assets/f751259a-0f2b-4e09-819f-bd6064847c2d" />


---

PS4 WebKitty V2 — Offline Jailbreak Server for ESP32-S3

Ported by Vegueta1 · Based on ArabPixel/WebKitty

A portable, fully offline PS4 jailbreak host that runs on an ESP32-S3 board. It creates its own Wi-Fi access point, serves the WebKitty exploit chain directly to your console, and requires no PC or internet connection after flashing.

The entire WebKitty project data is compressed to fit the 16 MB flash—nothing is removed or stripped. The ESP32-S3 port is fully functional and feature-equivalent to the original WebKitty project.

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

[Source: README hardware section]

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

· Downloads the latest WebKitty firmware from the Vegueta1 repository
· Lets you edit the Wi-Fi SSID and password
· Builds the LittleFS image
· Compiles with Arduino CLI
· Generates bootloader, application, LittleFS, and full-flash BIN files
· Flashes the ESP32-S3
· Includes BIN validation tools and SHA-256 verification

Download: WebKittyServerESP32S3.exe (MEGA)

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

Project Structure

File Purpose
WebKitty Server PS4-6.xx-14.02.bin Prebuilt full-flash binary
WebKitty Server PS4-6.xx-13.52.ino Arduino IDE server source
wk_inflate.c / .h Arduino IDE library source
partitions.csv ESP32-S3 partition layout
index.html Web flasher entry point
manifest.json Web flasher manifest

[Source: repository file list]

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

This structure keeps the “compression, not removal” clarification front and center, separates the two installation paths clearly, and puts the PS4 setup steps in the order users actually need them. redirects back to the main page upon completion. Firmware-Based Caching: Caches only what your specific firmware version requires instead of caching everything offline. Interface & Customization Themes & Layouts: Customizable layout modes with independent theme options. HEN Flavor Selector: Toggle between HEN and GoldHEN, with integrated GoldHEN version selection. Descriptive Payload Selection: Clear descriptions and unsupported payload loading protection. Multilingual Support: Dynamic language switcher.

Supported PS4 Firmware​

This table indicates firmware versions for which the current version of this repository provides a functional and tested exploit chain.

<img width="493" height="481" alt="Supported by this Repository" src="https://github.com/user-attachments/assets/e65b27ff-f4f0-4406-83d6-dcb51c909d02" />



https://youtu.be/-trfe6O2AJQ

Supported ESP32 S3 Boards

Should Work As-Is

✅ LilyGO T-Display S3 (16MB Flash / 8MB PSRAM)

ESP32-S3
16MB Flash
8MB PSRAM
Only caveat is the onboard display. The code doesn't use it, so it simply sits unused.

✅ ESP32-S3 DevKitC-1 N16R8

Almost a direct match to MON16R8
16MB Flash
8MB PSRAM
Probably the safest alternative target.

✅ Waveshare ESP32-S3 N16R8

Same memory configuration
LittleFS and Wi-Fi code should work unchanged.

✅ WeAct Studio ESP32-S3 N16R8

Should run exactly like the MON16R8.

⚠ Region Compatibility Notice:

The update adds universal region support, allowing the firmware to correctly handle different regional document paths so the User Guide loads as expected across all consoles.

Go here to flash it via Web Flasher: https://vegueta-1.github.io/PS4-WebKitty-V2-Offline-Jailbreak-Server-ESP32-S3/

How to use it:

- Go to Settings → Network → Set Up Internet Connection → Use Wi-Fi → Custom if not it will give you an error Connect the PS4 to ESP32-S3 Exploit-PS4 →Password is→ password→ IP Adress Settings- Automatic→ DHCP Host Name- Do Not Specify→ DNS Settings- Automatic→ MTU Settings- Automatic→ Proxy Server- Do Not Use.

-Test Connection

- Do not open the Internet Browser.

- Go to Settings → User's Guide / Helpful Info → User Guide



Copyright & Authors:
This project is licensed under AGPL‑3.0‑or‑later (see LICENSE).
Part of this repository was created by a group of anonymous contributors. We refer to all anonymous contributors simply as “anonymous.”

The original creator’s repository at https://github.com/ArabPixel/WebKitty is currently ONLINE.

Special thanks to the original creator for their work on this project.

🐱 WEB KITTY BIN MAKER for ESP32-S3

<img width="2557" height="1397" alt="Dashboard" src="https://github.com/user-attachments/assets/8e6524c9-3061-43cf-aa42-d7f66f4de9a3" />



🛠 For Advanced Users



Rebuild and generate updated BIN files whenever WebKitty receives new updates, without having to manually run multiple tools and scripts.



✨ Features
Pull the latest WebKitty updates directly from GitHub
Manage and edit payloads
Build LittleFS images
Compile firmware with Arduino CLI
Generate bootloader, application, LittleFS, and full-flash BIN files
Flash ESP32-S3 devices
BIN validation tools
Local PC test server
Release package builder with SHA-256 verification
📦 Build Archive Support
WEB KITTY BIN MAKER is designed to help you keep a copy of every build image you create for future use and testing.



📶 Wi-Fi Configuration
You can change the default SSID and password if you do not want to use the preconfigured settings.



 Target Hardware
ESP32-S3-WROOM-1 N16R8
16MB Flash
8MB PSRAM



⚠️ Beta Release
This tool is currently in Beta. Before reporting any issues, please make sure you have read the included guide, as it covers many common questions and setup procedures.



Download


Download the tool here: https://mega.nz/file/SgIygKRY#yy-O7-RrJrXM7nD_DMfyPW3wBRm64E-Sh6-yFR1Novc

SHA-256 Verification

File: WebKittyServerESP32S3.exe
SHA-256: dfac47a2db7a0b170e3b50a86b25a8810e7b96c144815e2588712516e2d113a5

Verify this checksum after downloading to ensure the file has not been modified or corrupted.

 Developed by Vegueta1

