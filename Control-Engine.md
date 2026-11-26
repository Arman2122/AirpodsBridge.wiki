The optional Control Engine adds two-way device controls on supported models, including direct changes to listening mode and access to live optical heart rate. It uses a local Windows service and requires **64-bit Windows**, a compatible **USB-attached Bluetooth adapter**, and the signed **usbip-win2** component. Standard BLE mode is available for battery and tray features.

<p align="center"><img src="https://github.com/Arman2122/AirpodsBridge/blob/v1.1.0/Docs/Images/Settings.png?raw=true" alt="AirPods control settings and the optional Control Engine in light and dark mode" width="720"></p>

## Enable controls

1. Pair your headphones in Windows and confirm audio works before setup.
2. In AirpodsBridge, open **Settings → AirPods control** and follow the Control Engine setup prompts. Use the compatibility check before proceeding with the adapter setup.
3. Reconnect your headphones. Open the popup and check whether your model's listening controls are available. See [Compatibility](https://github.com/Arman2122/AirpodsBridge/wiki/Compatibility) for model-specific features.

## Restore native Bluetooth

In **Settings → AirPods control**, choose **Restore native**. Once Windows has the adapter back, confirm it appears in Windows Bluetooth settings and reconnect your devices. Keep the app in standard BLE mode if the adapter is incompatible or the setup fails again.

[Radio Service documentation](https://github.com/Arman2122/AirpodsBridge/blob/main/Docs/RadioService.md) · [Troubleshooting](https://github.com/Arman2122/AirpodsBridge/wiki/Troubleshooting)