# TCL 50C7K — Google TV cleanup

A small, reversible debloat profile for the **TCL 50C7K**. It keeps the original Google TV home screen and is intended to leave the TV's normal family use intact.

It does **not** install a replacement launcher, require root, or uninstall apps. It only disables the packages listed in [debloat.txt](debloat.txt).

## What stays working

The profile deliberately leaves enabled:

- The original Google TV home screen and its launcher.
- Sky TV box and Fire Stick HDMI inputs.
- YouTube, Disney+, Netflix and Prime Video.
- HDMI, tuner, remote-control and TV input services.
- Google Cast and other casting services.
- The TCL firmware-update service.

The Fire Stick and Sky box are HDMI sources. Only connect to the **TV's** ADB address; do not connect to either HDMI device.

## What changes

The list targets TCL promotional content, background analytics/logging, retail-demo components and feedback/partner-install services.

It is intentionally conservative. It does not remove Google's own Google TV recommendations or sponsored cards, and it cannot remove adverts shown inside streaming apps.

## Device check

The profile is based on the TCL C7K G08 platform, Google TV 14, reference firmware **UTT2.250416.001 AU02**. A 50C7K on that build has been used as the reference, but your individual TV has not yet been checked.

Before applying anything, enable ADB debugging on the TV, accept its authorisation prompt, and confirm the model and firmware:

```powershell
$env:TV_HOST = "TV-IP-ADDRESS"
py -3 -m venv tools\venv
.\tools\venv\Scripts\python.exe -m pip install -r tools\requirements.txt
& .\tools\venv\Scripts\python.exe -I .\tools\tv.py --probe
```

**Stop if the model, Android version or firmware differs from the reference above.** The package names and their behaviour need checking against the actual build first.

## Apply

From the repository folder in PowerShell:

```powershell
$env:TV_HOST = "TV-IP-ADDRESS"
.\tools\disable.ps1 .\debloat.txt
```

The script records the original package states before making changes, checks that the current Home app and important TV input/Settings handlers are protected, then reads back the result. If it skips a package, leave it skipped. Do not use the `FORCE_*`, `TVINPUT_ALLOW` or `HANDLERS_ALLOW` overrides for this profile.

Packages are **disabled, not uninstalled**.

## Restore

Use the same TV address and the same list:

```powershell
$env:TV_HOST = "TV-IP-ADDRESS"
.\tools\restore.ps1 .\debloat.txt
```

The restore script uses the saved pre-change state, so packages that were already disabled before this cleanup stay disabled. Keep the recovery records in `~/.cleanyourtv/`; do not delete them.

## Important exclusions

These are deliberately not in the active debloat list:

- `com.google.android.apps.tv.launcherx` — the existing Google TV home.
- `com.google.android.tungsten.setupwraith` — can own saved Wi-Fi networks.
- `com.tcl.tv` and `com.tcl.tvinput` — TV, HDMI and input handling.
- `com.tcl.partnercustomizer` and `com.tcl.channelplus` — left alone to avoid disrupting Google TV home customisation and TV channel integration.
- `com.tcl.ttvs` — also provides firmware updates on the reference build.
- Streaming, casting, remote and screensaver packages.

In particular, do not add Netflix, Prime Video, YouTube, Disney+, HDMI/input or launcher packages to the list.

After applying, check Google TV Home, Sky, the Fire Stick, all four streaming apps, Settings and the remote. Reboot once and check them again. Turn ADB debugging off when finished.

## Files

- `debloat.txt` — the only package list used by this profile.
- `tools/disable.ps1` / `tools/disable.sh` — guarded apply scripts.
- `tools/restore.ps1` / `tools/restore.sh` — restore the recorded state.
- `tools/recovery.py` — records and rebuilds the restore plan.
- `tools/tv.py` — ADB-over-TCP client.
- `tools/requirements.txt` — Python dependencies.

The safety and ADB tooling is adapted from [CleanYourTV](https://github.com/Gathin23/cleanyourtv).
