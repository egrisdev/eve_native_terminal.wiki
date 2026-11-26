# Install

## What you need

- Windows 10 or 11, 64-bit.
- **Windows Terminal.** Windows 11 already has it. On Windows 10, install it from the Microsoft Store.
- EVE-NG, logged in with **Native console**. The HTML5 console runs in the browser and is not affected.

## Steps

1. Download `EVE-Windows-Terminal-<version>.msi` from the [latest release](https://github.com/egrisdev/eve_native_terminal/releases/latest).
2. Run it. Windows may show a SmartScreen warning because the installer is not code-signed; choose **More info > Run anyway**.
3. A message box appears and **Settings > Default apps** opens. Set **TELNET** to **EVE Windows Terminal**. On Windows 10 that is *Choose default apps by protocol* > TELNET.
4. Restart your browser.

Nothing else needs installing: no PuTTY, no runtime, no Windows Telnet Client.

Step 3 is once per Windows account. To open that Settings page again, run:

```
"C:\Program Files\EVE-WT\evewt.exe" --setup
```

## Update

Install the newer `.msi` over the old one. You can leave your console tabs open.

## Uninstall

*Settings > Apps > Installed apps > EVE Windows Terminal > Uninstall*. Telnet links then go back to the system's handler, which is PuTTY if the EVE-NG client pack is installed.
