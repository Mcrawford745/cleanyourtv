# Encrypted Wireless debugging

The normal client uses ADB over TCP. If the TV offers only encrypted **Wireless debugging**, pair it with Google's Android platform-tools first:

```powershell
adb pair TV-IP:PAIRING-PORT
adb connect TV-IP:CONNECTION-PORT
$env:TV_ADB_BINARY = "adb"
$env:TV_HOST = "TV-IP:CONNECTION-PORT"
& .\tools\venv\Scripts\python.exe -I .\tools\tv.py --probe
```

Use the pairing port and code shown on the TV's **Pair device with pairing code** screen. The connection port is shown on the main Wireless debugging screen and may change after a restart.

The tools use the already-paired ADB connection; they do not enable ADB or pair the TV themselves. Turn Wireless debugging off when finished.
