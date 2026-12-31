<img width="1816" height="544" alt="webkitty-banner v2" src="https://github.com/user-attachments/assets/5fa05222-7b55-4818-9ca2-0d63d9d1da7b" />


# PS4 WebKitty V2 — Offline Jailbreak Server for ESP32-S3 And now available for the ESP32-C3, ESP32-S2, and original ESP32 platforms.
**Ported by Vegueta1 · Based on ArabPixel/WebKitty**

A portable PS4 jailbreak host that runs on an ESP32-S3 board. It serves the WebKitty exploit chain directly to your console — no PC and no internet connection needed after flashing.

The entire WebKitty project data is compressed to fit the 16 MB flash — nothing is removed or stripped. The ESP32-S3 port is fully functional and feature-equivalent to the original WebKitty project.

Special thanks to the original creator for their work on this project.

---

## **1. Features**

- Offline PS4 jailbreak server — no internet connection required
- PS4 firmware support: **4.50–5.07** and **6.70–14.05**
- Auto-detection of console type and firmware version
- Multiple WebKit exploits: PSFree, Bad Hoist, CSSFontFace, slopkit
- Kernel exploits: Lapse, Netctrl, Sleirsgoevy's 6.7x
- Payload loader listening on port **9020**
- GoldHEN support with HEN flavor selector and GoldHEN version selection
- Firmware-based caching — caches only what your firmware needs
- Themes, layouts, and multilingual support
- Fully compressed, nothing removed — complete WebKitty data set on 16 MB flash

---

## **2. Choose Your Firmware Version**

WebKitty is available in two versions. Choose whichever best suits your setup:

| Version | How it connects | Best for |
|---|---|---|
| **1. Completely Offline (AP Mode Only)** | Creates its own Wi-Fi access point | Standalone use, no home Wi-Fi needed |
| **2. STA + AP Mode** ⭐ NEW | Connects to your home Wi-Fi, falls back to AP Mode automatically if the connection fails | Keeping your PS4 on your home network |

**STA + AP Mode also includes:** Wi-Fi network scanner, web-based Wi-Fi configuration from your phone or computer, optional static IP, forget saved Wi-Fi credentials from the configuration page, and manual AP Mode recovery with the BOOT button. 

-The new STA setup page shows the ESP32-S3 IP address on the page. Tap your Wi-Fi network, enter the password, then Test/Save/Connect. No Serial Monitor or router hunting. Use the ESP32-S3 IP as the PS4 Primary DNS. See the [WebKitty STA Setup Guide (PDF)](WebKitty_STA_Setup_Guide.pdf).

WebKitty V2 Offline Jailbreak Server

ESP32-C3 | ESP32-S2 | Original ESP32 (4 MB Flash)

I'm happy to announce that WebKitty V2 Offline Jailbreak Server is now available for the ESP32-C3, ESP32-S2, and original ESP32 platforms!

These versions support STA Mode + AP Mode, just like my existing ESP32-S3 edition.
I've successfully tested the firmware on real hardware and confirmed a successful jailbreak on my PS4 running firmware 9.60.

What's Different?

Unlike the ESP32-S3 edition, these are lightweight builds optimized for devices with 4 MB of flash storage.
To fit everything within the available space, I've removed several optional payloads.

Removed optional payloads:

    • nexHEN 
    • Older GoldHEN versions 
    • ps4debug-ng 
    • DB Rebuilder 
    • Linux payloads 
    
Still included:

    • GoldHEN v2.4b19.3 
    • Supported jailbreak chains 
    • Remaining tools and homebrew payloads 
    
      Note: The ESP32-S3 build remains the full version of WebKitty V2, with no payloads, tools, or features removed. The listed removals apply only to the 4 MB ESP32-C3, ESP32-S2, and original ESP32 builds.
      
 Network Modes
 
 Access Point (AP) Mode
 Station + Access Point (STA + AP) Mode
The setup process is identical to the existing WebKitty_STA_Setup_Guide.





Hardware Compatibility

The following requirements apply to my current firmware builds.

Platform	Flash	PSRAM Required	Compatible Hardware

ESP32-C3	4 MB+	No	ESP32-C3 Super Mini, Seeed Studio XIAO ESP32-C3, and other compatible boards

Original ESP32	4 MB+	No	ESP32-D0WD-V3 and other compatible boards

ESP32-S2	4 MB+	Yes	ESP32-S2FNR2 and other compatible PSRAM-equipped boards

ESP32-S3	16 MB+	Yes	ESP32-S3-WROOM-1 N16R8 and other compatible boards

Important notes:
    • ESP32-S2 and ESP32-S3 currently require PSRAM enabled. 
    • ESP32-C3 and original ESP32 builds do not require PSRAM. 
    • Compatibility with additional boards may vary depending on their hardware configuration. 
    • The ESP32-S3 edition retains its existing feature set.


---

## **3. Hardware Requirements**

You need an **ESP32-S3 board with 16 MB flash and 8 MB PSRAM** (N16R8).

**Confirmed working boards:**

| Board | Status | Notes |
|---|---|---|
| ESP32-S3-WROOM-1 N16R8 | ✅ | Primary target |
| ESP32-S3 DevKitC-1 N16R8 | ✅ | Recommended — safest alternative target |
| Waveshare ESP32-S3 N16R8 | ✅ | Same memory config |
| WeAct Studio ESP32-S3 N16R8 | ✅ | Runs like WROOM-1 |
| LilyGO T-Display S3 (16/8) | ✅ | Display remains unused |

---

## **4. Installation — Option 1: Web Flasher (Easiest)**

No desktop tool required. Works in **Chrome or Edge** with Web Serial support.

1. Connect your ESP32-S3 board to your computer with a USB cable.
2. Open the web flasher: **https://vegueta-1.github.io/PS4-WebKitty-V2-Offline-Jailbreak-Server-ESP32-S3/**
3. Click the flash button for the version you want (**STA + AP Mode** or **Completely Offline AP Mode Only**).
4. Select your board's serial port and confirm the install.
5. Wait for flashing to finish, then continue to **Section 6** (AP Mode) or **Section 7** (STA Mode) below.

---

## **5. Installation — Option 2: Image Bin Maker (Advanced / Customizable)**

The Image Bin Maker (`WebKittyServerESP32S3.exe`) automates the full build and flash process:

- Downloads the latest WebKitty firmware from the ArabPixel repository
- Lets you edit the Wi-Fi SSID and password
- Builds the LittleFS image
- Compiles with Arduino CLI
- Generates bootloader, application, LittleFS, and full-flash BIN files
- Flashes the ESP32-S3
- Includes BIN validation tools and SHA-256 verification

**Download — v1.2.6 RELEASED:** https://mega.nz/file/OxY21CrD#W6kRWVQacdG3fZSkXkAjY5yYEYw5fytsgwePak02_G4

**Guide:** Read the [Image Bin Maker Guide (PDF)](WEB%20KITTY%20SERVER%20ESP32%20S3%20%E2%80%93%20IMAGE%20BIN%20MAKER%20GUIDE.pdf) before reporting issues.

**SHA-256 (`WebKittyServerESP32S3.exe`):**
```
a6242b5db8378b1fbf2c204bba346ac4675de078bab8f0060b1317585eaf897f
```

**What's fixed and improved in v1.2.6:**

- **Critical bug fixed:** resolved an issue that could accidentally erase BIN files from your Arduino IDE folders.
- **Fully portable:** Arduino IDE is no longer required — all necessary cores and tools are installed inside the application's portable Workspace directory.
- **Your Arduino installation is safe:** the application no longer touches `%LOCALAPPDATA%\Arduino15`, keeping your existing ESP32 core installation intact.
- **Better performance:** optimized for faster operation, improved responsiveness, and a smoother experience.

❤️ **Please give credit where it's due** — considerable time and effort went into this project. If you use or share this work, credit to **Vegueta1** is appreciated. Thank you for your continued support!

Developed by Vegueta1
---

## **6. PS4 Setup — AP Mode (Completely Offline)**

After flashing the ESP32-S3:

1. On the PS4, go to **Settings → Network → Set Up Internet Connection → Use Wi-Fi → Custom**.
2. Connect to the ESP32-S3 access point: **`ESP32-S3 Exploit-PS4`**
3. Password: **`password`**
4. **IP Address Settings:** Automatic
5. **DHCP Host Name:** Do Not Specify
6. **DNS Settings:** Automatic
7. **MTU Settings:** Automatic
8. **Proxy Server:** Do Not Use
9. Run **Test Connection**.
10. Do **NOT** open the Internet Browser.
11. Go to **Settings → User's Guide / Helpful Info → User Guide**.

The User Guide loads the WebKitty interface from the ESP32-S3.

---

## **7. PS4 Setup — STA Mode (Home Wi-Fi)** ⭐ NEW

Follow these steps after flashing the **STA + AP Mode** firmware. Full visual walkthrough: [WebKitty STA Setup Guide (PDF)](WebKitty_STA_Setup_Guide.pdf).

### **Step 1 — First Power-On (AP Mode)**

The first time you power on the ESP32-S3, it starts in Access Point (AP) Mode because no Wi-Fi credentials are saved yet.

1. On your smartphone or computer, open Wi-Fi settings.
2. Connect to this network:
   - **Wi-Fi Name (SSID):** `ESP32-S3 Exploit-PS4`
   - **Password:** `password`
3. Open your web browser and go to: **http://192.168.1.1/setup**

This opens the new STA setup page, which also shows the ESP32-S3 IP address and device status.

### **Step 2 — Connect WebKitty to Your Home Wi-Fi**

On the configuration page:

1. Tap your home Wi-Fi network in the list (signal bars show strength) — or type your network name (SSID) manually.
2. Enter your Wi-Fi password. (If your network has no password, leave the field empty.)
3. *(Optional)* Open **Advanced** to set a static IP Address, Gateway, Subnet Mask, and DNS Server.
4. Click **Test / Save / Connect**. The page tests the connection before saving — if the test fails, nothing is saved and you can fix the password and try again.

After a successful test, your ESP32-S3 saves the settings, restarts, and connects to your home Wi-Fi. The setup page shows the ESP32-S3 IP address and device status — no Serial Monitor or router hunting.

> **Important:** If the connection fails, WebKitty automatically returns to AP Mode after approximately **15 seconds**. Reconnect to its access point and correct your Wi-Fi settings.

### **Step 3 — Your ESP32-S3 IP Address**

The setup page shows the ESP32-S3 IP address on the page (Device status card and the test-passed message). That is the IP you use as the PS4 Primary DNS in Step 4. In your router's device list, the ESP32-S3 shows up as **ESP32-S3_XXXXX**.

### **Step 4 — Configure Your PS4**

Your PS4 and ESP32-S3 must be on the **same home network**.

1. On the PS4, open **Settings → Network → Set Up Internet Connection**.
2. Choose **Use Wi-Fi**, then **Custom**.
3. Connect to your home Wi-Fi and continue through the setup.
4. When you reach **DNS Settings**, select **Manual** and enter:
   - **Primary DNS:** your ESP32-S3 IP address (from Step 3)
   - **Secondary DNS:** `62.210.38.177` (PS4 Update Blocker)

   Example — if your ESP32-S3 is `192.168.1.150`:
   ```
   Primary DNS:   192.168.1.150
   Secondary DNS: 62.210.38.177
   ```
   These are examples only — use your actual IP address.

5. Leave the remaining settings unchanged unless your network requires something different.
6. Complete the network configuration.

### **Step 5 — Launch WebKitty**

1. Return to the PS4 home screen.
2. Open **Settings → User's Guide / Helpful Info → User Guide**.

WebKitty loads directly from your ESP32-S3 through your home network!

---

## **8. Wi-Fi Configuration & Recovery**

**Change the default SSID/password:**

- **Web Flasher route:** uses the prebuilt bin as-is.
- **Image Bin Maker route:** edit the SSID and password in the tool before building the image.
- **STA + AP Mode:** configure your home Wi-Fi any time at `http://<ESP32-IP>/setup` (replace `<ESP32-IP>` with the board's current IP address).

**Force AP Mode** (access WebKitty without your home Wi-Fi):

1. Disconnect power from the ESP32-S3.
2. Press and hold the **BOOT** button.
3. Reconnect power while holding the button.

The ESP32-S3 starts in AP Mode.

**Forget saved Wi-Fi credentials:**

1. Open a browser and go to `http://<ESP32-IP>/setup`.
2. Click **Forget Wi-Fi**.

---

## **9. Troubleshooting**

**Wi-Fi connection problems (STA Mode):** If the ESP32-S3 fails to connect to your home network:

1. Verify your SSID is correct.
2. Double-check your Wi-Fi password.
3. Reconnect to the WebKitty access point (`ESP32-S3 Exploit-PS4` / `password`).
4. Open **http://192.168.1.1/setup** and reconfigure your Wi-Fi settings.

For step-by-step STA troubleshooting, see the [WebKitty STA Setup Guide (PDF)](WebKitty_STA_Setup_Guide.pdf).

> Note: Scanning for Wi-Fi networks may temporarily interrupt the ESP32-S3 access point for a few seconds.

---

## **10. Supported PS4 Firmware**

Current support: **4.50–5.07** and **6.70–14.05**. The table in the repository indicates which firmware versions have a tested and functional exploit chain.

---

## **11. Credits & License**

- Original WebKitty project: [ArabPixel/WebKitty](https://github.com/ArabPixel/WebKitty) — still online
- ESP32-S3 port: **Vegueta1**
- License: AGPL-3.0-or-later (see [LICENSE](LICENSE))
- Anonymous contributors are credited collectively as "anonymous."

Special thanks to the original creator for their work on this project.

---

## **12. Links**

- **Web Flasher:** https://vegueta-1.github.io/PS4-WebKitty-V2-Offline-Jailbreak-Server-ESP32-S3/
- **Original WebKitty:** https://github.com/ArabPixel/WebKitty
- **Image Bin Maker download (v1.2.6):** https://mega.nz/file/OxY21CrD#W6kRWVQacdG3fZSkXkAjY5yYEYw5fytsgwePak02_G4
- **Guides:** [Image Bin Maker Guide (PDF)](WEB%20KITTY%20SERVER%20ESP32%20S3%20%E2%80%93%20IMAGE%20BIN%20MAKER%20GUIDE.pdf) · [WebKitty STA Setup Guide (PDF)](WebKitty_STA_Setup_Guide.pdf)
- **WebKitty V2 Running from an ESP32-S3 Offline Host:** https://youtu.be/-trfe6O2AJQ
