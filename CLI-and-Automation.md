Use PowerShell, a Stream Deck action, or another local automation tool to control a running AirpodsBridge instance. Run commands from the executable's folder, or give your tool its full path.

## First command

```powershell
.\AirpodsBridge.exe --status
```

AirpodsBridge returns JSON with the device and connection state. Available battery, listening mode, and other fields depend on the hardware and active transport. If the command reports that AirpodsBridge is not running, start the app from Start or the portable folder and try again.

## Commands for the running app

| Command | Action |
| --- | --- |
| `--status` | Read live device status and available telemetry. |
| `--connect` or `--disconnect` | Request a connection or disconnection for the bound device. |
| `--toggle-connect` | Toggle the connection. |
| `--popup` | Toggle the tray popup. |
| `--settings` | Open Settings. |
| `--mode <value>` | Request `off`, `anc`, `transparency`, `adaptive`, or `cycle`. |

```powershell
.\AirpodsBridge.exe --connect
# Once the headphones have connected:
.\AirpodsBridge.exe --mode transparency
.\AirpodsBridge.exe --status
```

Connection changes complete asynchronously. Use a later status check if a script depends on the connection being ready. Listening mode commands require a compatible model and an active control connection. Check [Compatibility](https://github.com/Arman2122/AirpodsBridge/wiki/Compatibility) if a mode is unavailable.

For the full list of options, run `.\AirpodsBridge.exe --help` in PowerShell. For diagnostic logging, see [Collect a trace](https://github.com/Arman2122/AirpodsBridge/wiki/Troubleshooting#collect-a-trace).
