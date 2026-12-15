# Troubleshooting

## ADB will not connect

- Check that the TV is on and the computer is on the same local network.
- Confirm network debugging is enabled and use the TV's current IP address.
- Accept the **Allow USB debugging?** prompt on the TV.
- Run `tools/tv.py --probe` again. Do not make package changes if the probe cannot identify the TV.

If the TV only offers encrypted Wireless debugging, follow [the paired ADB instructions](../tools/native-adb.md).

## The replacement launcher does not start

Do not disable the stock launcher to try to force the handover. The documented install command uses `-StockLauncher none`, which leaves the stock package enabled. Check the install output and the TV's app list first.

## Return to Google TV Home

Use the TV's Settings to select Google TV Home as the default Home app. The stock launcher should still be enabled because the install instructions explicitly pass `-StockLauncher none`.

If Home or the remote behaves unexpectedly, stop making changes. Keep ADB debugging available until the stock Home screen and input switching have been checked again.

## HDMI inputs do not appear or switch

Use the TCL remote's original Input button. Do not disable `com.tcl.tv`, `com.tcl.tvinput`, or other TCL input services. The launcher's generic Inputs menu is not yet verified on this individual C7K firmware.

## Private DNS breaks connectivity

Return Private DNS to **Automatic** or **Off** in the TV's Network/Internet settings, then reconnect. DNS filtering can block some domains required by apps; it is not a reason to change router DNS for this setup.

## Finish securely

Turn network/ADB debugging off on the TV after setup and testing. Do not leave network debugging enabled for everyday use.
