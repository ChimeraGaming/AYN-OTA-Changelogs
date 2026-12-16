# AYN Thor - Software Changelog

## 2026
<details>
<summary>View 2026 updates</summary>

### Thor v1.0.0.492 (2026-12-16)
<details>
<summary>View changes</summary>

- Improved Wi-Fi 7 compatibility, resolving issues where certain Wi-Fi 7 networks could not be found or connected to.
- Updated the sensor driver to prevent unexpected restarts during gameplay.
- Fixed random restarts while the device was in sleep mode on some units.
- Fixed crashes when loading certain Android games.
- Fixed a black screen that could occur after opening Thor Settings on the bottom screen and turning the display on and off multiple times.
- Fixed flickering on the top screen when running power-intensive games on the bottom screen.

#### OTA Downloads

- [Google Drive (Official)](https://drive.google.com/file/d/1kG1099dGDLEK4edC9TIyNgSujbUiWfGj/view?usp=sharing)
- [Direct Download (Mirror)](https://share.monsterseemonsterdo.com/u/Thor_20261211_ota.zip)
- [MEGA (Mirror)](https://mega.nz/file/V5oiAIJC#jVxlwfS44PTPA123H3le4izzcZ6bwg8C3zylSKXzkmM)

#### Manual OTA Installation

- Download the OTA package from one of the links above.
- Copy the package directly to your SD card. Do not unzip or extract the file.
- Navigate to Settings > System > Thor OTA.
- Tap the icon in the top-right corner and select Local Update.
- Select the downloaded OTA package to begin installation.
- Once the update finishes, tap Restart.
- After rebooting, verify that your device is running v1.0.0.492.

</details>

### Thor v1.0.0.377 (2026-02-08)
<details>
<summary>View changes</summary>

- Added new **TCC theme settings** for the bottom screen, including Black Theme and Gray Theme.  
  The Black Theme was reverted to the previous version and set as the default.
- Added support for **custom audio EQ curves** and included several preset profiles such as:  
  Bass Boost, Treble Boost, Softer, Balanced, Dynamic, Clear, Smooth, and Custom curve options.  
  (Located under Thor Settings > Equalizer Settings.)

</details>

### Thor v1.0.0.372 (2026-01-29)
<details>
<summary>View changes</summary>

- Added **OLED Ultra Black Mode** in Odin Settings > Advanced Settings to reduce color shift and the “mura effect” at extremely low brightness levels, especially when dark mode is enabled.
- Fixed an issue that caused the battery gauge to incorrectly report 1 percent.
- Added support for automatically binding Home/Return buttons to the active touch screen or the focus-locked screen.
- Fixed the on-screen volume slider not functioning correctly with Bluetooth earbuds and wired headphones.

</details>

### Thor v1.0.0.360 (2026-01-13)
<details>
<summary>View changes</summary>

- Fixed an issue in the Bilibili app where sliding on the screen to adjust brightness would incorrectly adjust the brightness of both displays.
- Made the smart fan speed more aggressive to address overheating issues in high-performance mode.
- Added customizable fan speed curves in Smart Fan Mode.
- Fixed an issue where third-party Android launcher icons were not displayed on the lower screen (requires opening via the search bar).
- Fixed an issue where the maximum custom fan speed was limited to 70 percent in TCC and Game Assistant.
- Fixed washed-out icon and wallpaper colors on the upper screen after exiting HDR video playback or HDR streaming.
- Updated Wi-Fi firmware to resolve connection failures and system freeze or reboot issues.
- Updated audio EQ configuration to improve speaker bass performance.
- Added OLED screen protection features, including dynamic anti-image retention and burn-in protection.
- Added support for 80 percent charge limit, 5V2A, and 9V2A charge limits when battery State of Health is below 80 percent.

</details>
</details>

---

## 2025
<details>
<summary>View 2025 updates</summary>

### Thor v1.0.0.293 (2025-11-20)
<details>
<summary>View changes</summary>

- Fixed broken app switcher and task manager when using alternative launchers.
- Added support to pin the on-screen keyboard to the bottom screen.
- Added support for DisplayPort output when docked.
- Fixed system freeze during the first screen mirroring attempt after factory reset on Wi-Fi 7 networks.
- Added option to hide Android navigation bar from the bottom screen.
- Enabled maximum fan speed in custom fan mode.
- Fixed random line artifacts on screen edges when launching JScreenFix.
- Added boot animation.
- Added option to disable the power button while the device is closed.
- Prevented system wake on charging cable plug-in when the lid is closed.
- Added support for using the AYN key to wake the screen.

</details>

### Platform Support Update - Linux (2025-10-28)
<details>
<summary>View changes</summary>

- Updated to Linux mainline kernel v6.17.5.
- Restructured common AYN device tree.
- Updated device tree and driver support for Odin2 product family.
- Added initial device tree and driver support for Thor.

</details>

### Thor v1.0.0.279 (2025-10-20)
<details>
<summary>View changes</summary>

- Fixed system crash when setting Android stock wallpaper with an image below 1240×1080 resolution.
- Fixed TCC clock displaying only 12-hour format regardless of system setting.
- Fixed inability to unlock the device when lock screen password was enabled and TCC was set to “bottom screen only” mode.
- Fixed bottom screen lighting up unexpectedly and TCC becoming unresponsive when using vertical screen apps in top-screen-only mode.
- Added support for setting wallpapers independently on the bottom screen.
- Fixed occasional wake and sleep failures when rapidly opening or closing the lid.

</details>
</details>