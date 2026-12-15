# Troubleshooting

## ADB will not connect

- Check that the TV is on and the computer is on the same local network.
- Confirm ADB debugging is enabled and use the TV's current IP address.
- Accept the **Allow USB debugging?** prompt on the TV.
- Run `tools/tv.py --probe` again. Do not run the debloat list if the probe cannot identify the TV.

If the TV only offers encrypted Wireless debugging, follow [the paired ADB instructions](../tools/native-adb.md).

## A package was skipped

The apply script protects the active Home app, saved Wi-Fi ownership, HDMI/input drivers and Settings handlers. A skipped package is a safety result, not a failure. Leave it out of the list; do not bypass the guard.

## Something stops working

Restore using the same TV address and exact same list:

```powershell
$env:TV_HOST = "TV-IP-ADDRESS"
.\tools\restore.ps1 .\debloat.txt
```

Then restart the TV and check Home, HDMI inputs and Settings. Keep the recovery record in `~/.cleanyourtv/` until everything has been checked.

## Finish securely

Turn ADB debugging off on the TV after setup. Do not leave network debugging enabled for everyday use.
