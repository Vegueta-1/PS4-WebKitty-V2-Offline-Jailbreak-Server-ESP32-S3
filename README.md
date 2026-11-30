<img width="1536" height="460" alt="Designer" src="https://github.com/user-attachments/assets/f751259a-0f2b-4e09-819f-bd6064847c2d" />


PS4 WebKitty V2 Offline Jailbreak Server ESP32 S3

An offline PS4 jailbreak host based on ArabPixel/WebKitty, ported to the ESP32-S3 platform for a portable and self-contained jailbreak solution.

Supports a wide range of PlayStation 4 firmware versions without requiring an internet connection.

WebKitty


A modular collection of WebKit-based exploit chains for the PlayStation 4. (Formerly known as PSFree Enhanced)

Features Core Exploit & Execution Auto-detection: Automatically detects console type and firmware version. WebKit Exploits: Entry point via the console's web browser using PSFree, Bad Hoist, CSSFontFace or slopkit. Kernel Exploits: Escalates privileges to kernel level using Lapse, Netctrl, or Sleirsgoevy's 6.7x. Payload Loader: After successful kernel exploitation, payloads or listens for incoming payloads on port 9020. Barebone Jailbreak Experience option: Executes the exploit in a minimal DOM footprint and automatically redirects back to the main page upon completion. Firmware-Based Caching: Caches only what your specific firmware version requires instead of caching everything offline. Interface & Customization Themes & Layouts: Customizable layout modes with independent theme options. HEN Flavor Selector: Toggle between HEN and GoldHEN, with integrated GoldHEN version selection. Descriptive Payload Selection: Clear descriptions and unsupported payload loading protection. Multilingual Support: Dynamic language switcher.

Supported PS4 Firmware​

This table indicates firmware versions for which the current version of this repository provides a functional and tested exploit chain.

<img width="508" height="414" alt="Supported by this Repository" src="https://github.com/user-attachments/assets/788ba0e6-a093-4036-8ea2-e58e0299f7e5" />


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

<img width="493" height="481" alt="Supported by this Repository" src="https://github.com/user-attachments/assets/17b13ca3-196c-4067-9372-00d667c098d4" />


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

