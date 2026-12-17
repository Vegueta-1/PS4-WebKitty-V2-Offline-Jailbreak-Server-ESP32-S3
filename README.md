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

· PS4 firmware support: 4.50–5.07 and 6.70–14.04

· Auto-detection of console type and firmware version

· Multiple WebKit exploits: PSFree, Bad Hoist, CSSFontFace, slopkit

· Kernel exploits: Lapse, Netctrl, Sleirsgoevy’s 6.7x

· Payload loader listening on port 9020

· GoldHEN support with HEN flavor selector and GoldHEN version selection

· Firmware-based caching — caches only what your firmware needs

· Themes, layouts, and multilingual support

· Fully compressed, nothing removed — complete WebKitty data set on 16 MB flash

Available Firmware Versions

WebKitty is available in two versions:

1. WebKitty Server: Completely Offline

Dedicated AP Mode.
Designed for standalone use without a home Wi-Fi connection.

2. WebKitty Server: STA + AP Mode

Connects directly to your home Wi-Fi.
Includes Wi-Fi configuration and management.
Automatically falls back to AP Mode if the connection fails.

Choose whichever version best suits your setup!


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


WebKitty Server: New STA + AP Mode Support!
New Feature Release: Connect WebKitty Directly to Your Home Wi-Fi!

I'm excited to introduce a new feature for WebKitty Server on ESP32-S3!

WebKitty now supports STA (Station) Mode and AP (Access Point) Mode, giving users more flexibility when connecting their PS4 to the exploit server.

Previously, WebKitty operated as a completely offline access point. With this new firmware version, you can connect the ESP32-S3 directly to your existing home Wi-Fi network while keeping your PS4 connected to the same network.

What's New?

STA Mode Support: Connect the ESP32-S3 directly to your home Wi-Fi network.

AP Mode Support: Continue using WebKitty through its dedicated Wi-Fi access point.

Wi-Fi Network Scanner: Easily scan for and select available wireless networks.

Web-Based Wi-Fi Configuration: Configure your network directly from your phone or computer.

Static IP Support: Optionally assign a fixed IP address to your ESP32-S3.

Automatic AP Fallback: If the ESP32 cannot connect to your saved Wi-Fi network, it automatically returns to AP Mode.

Wi-Fi Credential Management: Forget saved Wi-Fi settings directly from the configuration page.

Manual AP Mode Recovery: Force AP Mode using the ESP32-S3 BOOT button.

WebKitty STA Mode: Setup Guide

Follow these instructions after flashing the new WebKitty Server STA + AP Mode firmware to your ESP32-S3.

🔹 Step 1: Initial Setup (AP Mode)

When you power on your ESP32-S3 for the first time, it will automatically start in Access Point (AP) Mode because no Wi-Fi credentials have been saved.

1. Using your smartphone or computer, open your Wi-Fi settings.

2. Connect to the following network:

Wi-Fi Name (SSID): ESP32-S3 Exploit-PS4
Password: password

3. Once connected, open your web browser and navigate to:

🌐 http://192.168.1.1/setup

This opens the WebKitty Wi-Fi configuration page.

🔹 Step 2: Connect WebKitty to Your Home Wi-Fi

From the configuration page:

Click Scan Wi-Fi to search for available networks.
Select your home Wi-Fi network from the list.
Alternatively, manually enter your network name (SSID).
Enter your Wi-Fi password.
If your network doesn't require a password, leave that field empty.
Optionally, enable Use Static IP to manually configure:
IP Address
Gateway
Subnet Mask
DNS Server
Click Save and Reboot.

Your ESP32-S3 will restart and attempt to connect to your home Wi-Fi network.

Important: If the connection fails, WebKitty will automatically return to AP Mode after approximately 15 seconds.

You can then reconnect to its access point and correct your Wi-Fi settings.

🔹 Step 3: Find Your ESP32-S3 IP Address

Once WebKitty successfully connects to your home Wi-Fi, you'll need its assigned IP address.

There are two ways to find it.

Option A: Arduino Serial Monitor

Connect your ESP32-S3 to your computer.
Open the Arduino IDE Serial Monitor.
Set the baud rate to 115200.
Look for the message:
STA: connected


The ESP32's assigned IP address will be displayed.

Option B: Router Configuration Page

Open your router's administration page.
Navigate to the connected devices or DHCP client list.
Look for a device named WebKitty.
Note its assigned IP address.

You'll use this address when configuring your PS4.

🔹 Step 4: Configure Your PS4

Your PS4 and ESP32-S3 must be connected to the same home network.

On your PS4:

Open Settings.
Navigate to Network.
Select Set Up Internet Connection.
Choose Use Wi-Fi.
Select Custom.
Continue through the network configuration.
When prompted for DNS settings, select Manual.

Enter the following:

Primary DNS:

Your ESP32-S3 IP Address


Secondary DNS:

Ps4 Update Blocker 62.210.38.177


For example, if your ESP32-S3 is assigned 192.168.1.150 and Blocker 62.210.38.177, configure:

Primary DNS:   192.168.1.150
Secondary DNS: 62.210.38.177


These addresses are examples. Use the actual IP addresses assigned to your devices.

Leave the remaining settings unchanged unless your network requires something different.

Complete the network configuration.

  Step 5: Launch WebKitty

Once your PS4 network settings are configured:

Return to the PS4 home screen.
Open Settings.
Select User's Guide/Helpful Info.
Open User's Guide.

WebKitty should now load directly from your ESP32-S3 through your home network!

   Additional Features and Troubleshooting
   Force Access Point Mode

If you need to access WebKitty without using your home Wi-Fi:

Disconnect power from your ESP32-S3.
Press and hold the BOOT button.
Reconnect power while holding the button.

The ESP32-S3 will start in AP Mode.

🗑️ Forget Saved Wi-Fi Credentials

To remove the currently saved Wi-Fi configuration:

Open a browser.
Navigate to:
http://<ESP32-IP>/setup


Replace <ESP32-IP> with your ESP32-S3's current IP address.

Click Forget Wi-Fi.
⚠️ Wi-Fi Connection Problems

If your ESP32-S3 fails to connect to your home network:

Verify that your SSID is correct.
Double-check your Wi-Fi password.
Reconnect to the WebKitty access point.
Open http://192.168.1.1/setup.
Reconfigure your Wi-Fi settings.

Note: Scanning for Wi-Fi networks may temporarily interrupt the ESP32-S3 access point for a few seconds.



 
