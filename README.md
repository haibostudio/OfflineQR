<img src="assets/OfflineQR.png" width="88" height="88" alt="OfflineQR icon">

# OfflineQR

**Create QR codes with ease and privacy.**

OfflineQR by Haibo Studio is a free, portable QR code generator for Windows x64. Create a code for a website, a message, or a Wi-Fi network, then copy the image or save a PNG. Generation and export work offline.

**[Download OfflineQR 1.0.0 for Windows x64](../../releases/tag/v1.0.0)**

## Screenshots

### Website QR generation

<img src="assets/OfflineQR-Website.png" width="554" alt="OfflineQR Website tab with a QR code for https://example.com">

### Multilingual text QR generation

<img src="assets/OfflineQR-Text.png" width="554" alt="OfflineQR Text tab with English, Chinese, Japanese and French greetings and their QR code">

### Wi-Fi QR generation

<img src="assets/OfflineQR-WiFi.png" width="554" alt="OfflineQR Wi-Fi tab showing a WPA/WPA2 QR code for the ExampleWiFi network with the password field masked">

## Download and run

1. Open the [OfflineQR 1.0.0 release](../../releases/tag/v1.0.0). Under **Assets**, download `OfflineQR-1.0.0-Windows-x64.zip`. Choose the Windows ZIP rather than GitHub’s source archives.
2. To verify the download, compare the ZIP’s SHA-256 with the published `OfflineQR-1.0.0-Windows-x64.zip.sha256` file.
3. In File Explorer, select **Extract All**. Open the extracted `OfflineQR` folder and run `OfflineQR.exe`. Keep the `_internal` folder beside the executable.

**System requirements** — Windows x64. No installer, separate Python installation, or administrator privileges are needed for normal use.

**Unsigned application** — Windows may display an unknown-publisher warning. Check the download source and checksum. If you’re unsure, don’t run the application.

## Create a QR code

| Tab | What to enter |
| --- | --- |
| Website | An HTTP or HTTPS address. OfflineQR adds HTTPS if you omit the scheme. |
| Text | A message in one or more languages. Spaces, line breaks, and emoji are preserved. |
| Wi-Fi | A network name and security type (WPA/WPA2, WEP, or None). Enter a password if required and select Hidden network when appropriate. |

Choose **Small**, **Medium**, or **Large**, then select **Generate QR Code**. The preview shows the output dimensions, which vary with the content and size setting.

Use **Copy Image** to paste the full image into another application or **Save PNG** to choose a file location. After editing, generate a new code to enable export again. **Clear** resets the active form and preview.

## Privacy and sharing

OfflineQR processes input on your device and keeps no input history. **Anyone who can scan a QR code can read its contents.** A Wi-Fi code includes the credentials even when the password field is masked. Share it only with trusted recipients.

Clearing the form leaves saved files, clipboard history, and copies in other applications intact. Visiting a website or opening the YouTube channel requires internet access.

## Credits

[Haibo Studio on YouTube](https://www.youtube.com/@haibostudio) · Copyright © 2026 Haibo Studio

Third-party credits and licenses are included in `THIRD_PARTY_NOTICES.txt` in the download. OfflineQR includes software developed by the University of California, Berkeley.
