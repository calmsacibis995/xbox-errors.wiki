16 - dashboard - Internal clock cannot be set.

This happens when the Xbox tries to boot to the stock dashboard in order to have you set the current date/time. but fails to load the menu. This happens if you:

* Just replaced the HDD and are missing your clock capacitor or left your Xbox unplugged for a few hours.
* Erased the Microsoft dashboard files (which contain the clock setting) and are missing your clock capacitor or left your Xbox unplugged for a few hours.
* Have a revision 1.6 Xbox and an old (before 2004) BIOS installed without a clock loop patch and are missing your clock capacitor.

Try starting the Xbox with the Eject button instead of the power button in case it has a dual-boot configuration. If that fails, but you do have a modchip installed, boot into AID or Slayers and try installing the stock dashboard back on your HDD’s C: partition. You can also hotswap your HDD with another Xbox to reinstall the Microsoft dashboard. After the Xbox boots up and is able to set the clock successfully, update your BIOS or softmod to a more recent version to avoid this in the future.