| Symptom | First check |
| --- | --- |
| No tray icon | Open the notification-area overflow. If the app is not running, launch it from Start or your portable folder. |
| Headphones connect but battery is blank | Confirm the correct pair is selected in AirpodsBridge. Bring the case near the PC, open the lid, and give the app time to receive a new advertisement. |
| Listening controls or heart rate are missing | Check the [model requirements](https://github.com/Arman2122/AirpodsBridge/wiki/Compatibility), confirm the Control Engine is active, and reconnect the headphones. For heart rate, check **Settings → Health** while wearing a supported pair. |
| Call audio sounds muffled | Check which microphone the calling app selected and whether Windows switched to the hands-free audio profile. Try a separate microphone and confirm the AirPods or Beats stereo device is selected for playback. |
| Bluetooth stops working after enabling the Control Engine | Use **Settings → AirPods control → Restore native**. Confirm the adapter is visible in Windows Bluetooth settings before trying again. |

## Collect a trace

1. Quit AirpodsBridge from its tray menu and open PowerShell in the folder containing the executable.
2. Run the command below, reproduce the problem once, and note what you did and when it occurred.
3. Find the log at `%LOCALAPPDATA%\AirpodsBridge\AirpodsBridge.log`, or next to the executable in portable mode. Review it and redact device addresses, serial numbers, usernames, and other personal information before sharing it publicly.

~~~powershell
.\AirpodsBridge.exe --trace
~~~

For a bug report, include the AirpodsBridge version, Windows build, headphone model, adapter model if known, and whether the Control Engine was active. Include what you expected, what happened, and the shortest steps that reproduce it.

[Report a bug](https://github.com/Arman2122/AirpodsBridge/issues/new/choose) · [Report a security issue privately](https://github.com/Arman2122/AirpodsBridge/security/policy)