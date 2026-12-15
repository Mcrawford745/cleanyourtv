# TCL C7K — personal Google TV setup

A small, reversible setup for the **50-inch TCL C7K**. It combines the CleanYourTV replacement launcher, optional AdGuard Private DNS on the TV itself, and a device-checked debloat profile.

This repository is a personal configuration, not a claim that every C7K firmware build behaves identically. The TV has not yet been probed, so the debloat list is deliberately empty.

## What this setup is intended to keep working

- Sky TV box and Fire Stick through the TV's HDMI inputs.
- YouTube, Disney+, Netflix and Prime Video, when installed.
- The TCL TV/input stack, remote, casting and firmware updates.
- The original Google TV launcher as a fallback.

The replacement launcher does not replace streaming apps or HDMI devices. It provides a simpler Home screen for launching installed apps and accessing TV inputs. HDMI switching must be checked on the actual TV before relying on it.

## Before changing the TV

1. Find the TV's IP address in its network settings.
2. Enable ADB/network debugging in Developer options and accept the computer's authorisation prompt on the TV.
3. From PowerShell at the repository root, install the Python requirements and identify the exact firmware:

```powershell
$env:TV_HOST = "TV-IP-ADDRESS"
py -3 -m venv tools\venv
.\tools\venv\Scripts\python.exe -m pip install -r tools\requirements.txt
.\tools\venv\Scripts\python.exe -I .\tools\tv.py --probe
```

Keep the complete probe output. Do not apply a debloat list based only on the model name. If the model, Android version or build differs from the community reference, package behaviour needs checking first.

## Install the replacement launcher

Requirements: a JDK compatible with the Gradle project, Android SDK/platform tools, and the Python requirements above.

Run the install script from the repository root:

```powershell
$env:TV_HOST = "TV-IP-ADDRESS"
.\launcher\build-and-install.ps1 -TvHost $env:TV_HOST -StockLauncher none
```

**Keep `-StockLauncher none`.** It tells the installer not to disable the existing stock launcher. The script installs and starts CleanYourTV, then makes it the Home activity; the Google TV launcher package remains enabled as a fallback. Do not add `-InputKeyService` or `-HomeKeyService` on the first pass. Those remote-key helpers are optional and should only be considered after the normal remote behaviour has been tested.

After installation, check the launcher app grid and open each app the household uses. Open the launcher's Inputs menu and test the Sky box and Fire Stick. Also test the physical remote's Home, Back, Settings and Input buttons. If the Inputs menu does not switch sources correctly, use the TCL remote's original Input button and do not disable or debloat TCL input services.

### Return to the stock home screen

Use the TV's Settings to change the default Home app back to **Google TV Home** (the stock launcher). The stock launcher is intentionally left enabled by the install command above. If the TV's menus differ, stop and check before running any ADB recovery command; do not factory-reset as a first response.

## Optional: AdGuard DNS on this TV only

If the TCL firmware exposes Android's Private DNS setting, set the provider hostname to:

```
dns.adguard-dns.com
```

Look under the TV's Network/Internet settings for **Private DNS**. This changes DNS for the TCL TV only; it does not configure the router or the Fire Stick/Sky box connected by HDMI. If the setting is absent, leave DNS unchanged for now rather than guessing at hidden firmware settings.

AdGuard DNS can block many ad and tracking domains, but it is not a universal ad blocker. It cannot reliably remove ads delivered from the same domains as the content, including many YouTube ads. The replacement launcher removes the sponsored Google TV Home feed from the normal Home experience; DNS is a separate, optional layer.

## Debloating: intentionally on hold until the TV is identified

`debloat.txt` is currently a placeholder. No package is approved for disabling yet. The community C7K profile is a reference, not proof that the same package names and dependencies exist on this particular TV.

After the probe output is reviewed, add only packages confirmed on this exact firmware. Preserve the TCL TV/input packages, Google TV setup/network components, the stock launcher, streaming apps, casting and firmware-update components unless there is specific evidence that changing one is safe. Disable rather than uninstall, and retain a tested restore path.

## Files

- `launcher/` — CleanYourTV Android TV launcher source and build/install scripts.
- `tools/tv.py` — ADB-over-TCP probe and command client.
- `tools/requirements.txt` — Python dependencies for the TV client.
- `debloat.txt` — deliberately empty until the actual TV firmware is checked.
- `docs/TROUBLESHOOTING.md` — setup cautions and recovery notes.

The launcher source and its included assets retain their upstream licences. This fork is not affiliated with TCL, Google or the CleanYourTV upstream maintainer.
