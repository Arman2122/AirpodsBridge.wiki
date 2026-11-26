## Install and pair

1. Check that your PC runs Windows 10 (1809 or later) or Windows 11 and has Bluetooth Low Energy. Pair your AirPods or Beats in **Windows Settings → Bluetooth & devices**.
2. Open [Releases](https://github.com/Arman2122/AirpodsBridge/releases/latest). Choose the **per-user installer** (the file ending in .exe) or extract the **portable ZIP** and run `AirpodsBridge.exe`.
3. On first launch, select your paired headphones if prompted. You can start in standard Bluetooth Low Energy (BLE) mode and enable the optional [Control Engine](https://github.com/Arman2122/AirpodsBridge/wiki/Control-Engine) later.
4. Left-click the notification-area icon for battery and device controls. Right-click for quick actions and **Settings**. Check the tray overflow if Windows hides the icon.

## Choose a download

| Release asset | Use it for |
| --- | --- |
| `AirpodsBridge-<version>-win32.exe` | Regular per-user installation, with a Start menu entry. |
| `AirpodsBridge-<version>-win32-portable.zip` | Running from an extracted folder. To keep settings and logs there, put an empty `portable` file beside the executable before starting it. |
| `SHA256SUMS.txt` | Comparing the SHA-256 digest of your download with the published value. |

In PowerShell, replace the example filename with the asset you downloaded.

~~~powershell
Get-FileHash -LiteralPath '.\AirpodsBridge-1.1.0-win32.exe' -Algorithm SHA256
~~~

## Set up everyday controls

Open **Settings** from the tray menu to configure low-battery alerts, pause on ear removal, audio routing, and shortcuts. Start with the features you use, then check [Compatibility](https://github.com/Arman2122/AirpodsBridge/wiki/Compatibility) before enabling listening modes or optical heart rate.