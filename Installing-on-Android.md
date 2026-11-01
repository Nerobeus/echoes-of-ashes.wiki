The Android builds are not on the Play Store: they are APK files from the
[release of 1 November 2026](https://github.com/Nerobeus/echoes-of-ashes/releases/tag/android-2026-11-01), signed with a
development key. Both are standalone (the world and the music are inside the APK) and hold the safe edition of the game.
They need no network access.

| Device | File | Requires |
|---|---|---|
| Phone | `le-choeur-des-cendres-android-2026-11-01.apk` (241 MB) | Android 9 or later, about 500 MB free |
| Watch | `le-choeur-des-cendres-wearos-2026-11-01.apk` (240 MB) | Wear OS 3 or later (Galaxy Watch4 and later, Pixel Watch…), about 500 MB free |

## Phone

### Directly on the phone

1. On the phone, open the
   [release page](https://github.com/Nerobeus/echoes-of-ashes/releases/tag/android-2026-11-01) and download
   `le-choeur-des-cendres-android-2026-11-01.apk`.
2. Open the downloaded file (from the browser's downloads, or the *Files* app).
3. Android says that the browser is not allowed to install apps: tap **Settings**, turn on **Allow from this source**, then
   go back.
4. Tap **Install**. If Play Protect warns about an unknown app, choose **More details**, then **Install anyway**.
5. Open *Le Chœur des Cendres*. You can then delete the downloaded APK to get its space back.

### From a PC, over USB

1. Install [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) on the PC (it holds
   `adb`).
2. On the phone, open **Settings › About phone** and tap **Build number** seven times: the developer options appear.
3. In **Settings › System › Developer options**, turn on **USB debugging**.
4. Plug the phone in, then accept the *Allow USB debugging?* prompt on the phone.
5. On the PC:

   ```
   adb install le-choeur-des-cendres-android-2026-11-01.apk
   ```

## Wear OS watch

A watch has no browser to install an APK from, so the APK goes through `adb`, from a PC or from a phone app. It uses the
watch's Wi-Fi: the watch and the PC (or the phone) must be on the same network. Keep the watch on its charger during the
install: the Wi-Fi stays on, and 240 MB take a few minutes.

### Turn on wireless debugging (once)

1. On the watch, open the **About** screen of the settings and tap the build number seven times:
   - Pixel Watch: **Settings › System › About › Versions › Build number**;
   - Galaxy Watch: **Settings › About watch › Software information › Software version**.
2. In **Settings › Developer options**, turn on **ADB debugging**, then **Wireless debugging**. Accept the prompt.
3. Open **Wireless debugging**. It shows the watch's address, for example `192.168.1.42:41567`.

### From a PC

1. Install [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) on the PC.
2. On the watch, in **Wireless debugging**, tap **Pair new device**. The watch shows a pairing code and a second address,
   with another port.
3. On the PC, pair with that second address, then type the code:

   ```
   adb pair 192.168.1.42:37123
   ```

4. Connect to the address of the **Wireless debugging** screen (not the pairing one), then install:

   ```
   adb connect 192.168.1.42:41567
   adb install le-choeur-des-cendres-wearos-2026-11-01.apk
   ```

   With several devices connected, name the watch: `adb -s 192.168.1.42:41567 install …`.
5. When it says `Success`, disconnect (`adb disconnect`) and turn **Wireless debugging** off on the watch: it uses the
   battery.

Pairing is needed only once per PC. Later installs only need steps 4 and 5, with **Wireless debugging** turned on again
(its port changes each time).

### From a phone, without a PC

Some phone apps speak `adb` over Wi-Fi and can send an APK to the watch, for example *Wear Installer 2* or *Bugjaeger*
(third-party apps, not related to this project). Download the watch APK on the phone, turn on wireless debugging on the
watch as above, then follow the app: it asks for the watch's addresses and the pairing code.

### On the watch

The watch gets two icons:
- **Le Chœur des Cendres**: 3D at 233 × 233, doubled, like the ESP32 watch. Lighter on the battery.
- **Chœur 466**: native 466 × 466 3D, sharper.

## Updating and uninstalling

- To update, install the newer APK over the old one (same steps). Your saves stay.
- If Android refuses with *App not installed*, or `adb` with `INSTALL_FAILED_UPDATE_INCOMPATIBLE`, the new APK was signed
  with another key. Uninstall the old app first, which deletes its saves.
- Saves live inside the app: uninstalling it deletes them.
