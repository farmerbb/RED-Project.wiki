**Raiden Legacy** contains four arcade games from the Raiden series.  The collection can be purchased on Steam [here](https://store.steampowered.com/app/407600/Raiden_Legacy__Steam_Edition/), as well as on GOG [here](https://www.gog.com/en/game/raiden_legacy), Google Play [here](https://play.google.com/store/apps/details?id=com.dotemu.raidenlegacy) and Amazon Appstore [here](https://www.amazon.com/DotEmu-Raiden-Legacy/dp/B00ANJ7O6G/).

All four games in this compilation can be extracted, and all except Raiden Fighters can be run using the latest version of MAME (or the "MAME - Current" core in RetroArch). The original Raiden game also runs in FinalBurn Neo, but with graphical glitches.

## ROM Extraction Instructions

### Steam and GOG Versions

These instructions are for a Debian-based Linux distro.  For Windows, follow these instructions using WSL.

1. Open up a terminal window and navigate to the to the "roms" folder inside your Raiden Legacy install.

* For WSL, the easiest way to do this is to open the folder in Windows explorer and type `bash` into the address bar.

2. Install the required dependencies by running:

```
sudo apt install nodejs zip wget
```

3. Download the dotemu2mame.js conversion script by running:

```
wget https://gist.githubusercontent.com/cxx/81b9f45eb5b3cb87b4f3783ccdf8894f/raw/5b5e677d2d904071888fe7ea08a83c50ab9ba1cb/dotemu2mame.js
```

4. Run the script using:

```
node dotemu2mame.js raiden
node dotemu2mame.js rdft
node dotemu2mame.js rdft2
node dotemu2mame.js rfjet
```

* The converted games are saved as *.zip files inside the "roms" folder.

### Android Version (Google Play)

1. Copy the OBB file for Raiden Legacy to your computer; this can be done a few different ways:

* If you have ADB installed on your computer, connect your device and run this command:

```
adb pull /sdcard/Android/obb/com.dotemu.raidenlegacy
```

* Or, use a file manager on your Android device to copy the OBB from the "Android/obb/com.dotemu.raidenlegacy" folder, then send it to your computer.

2. Navigate to the "com.dotemu.raidenlegacy" folder, change the file extension on the OBB file from ".obb" to ".zip", then unzip the file.

3. Navigate to the "roms" folder, then continue by following the Steam Version's instructions above.

### Android Version (Amazon Appstore, Humble Bundle)

1. Copy the APK file for Raiden Legacy to your computer; this can be done a few different ways:

* If you have ADB installed on your computer, connect your device and run this command:

```
adb pull `adb shell pm path com.dotemu.raidenlegacy | sed "s/package://g"`
```

* Or, use a file manager on your Android device to copy the APK, then send it to your computer.

2. Change the file extension on the APK file from ".apk" to ".zip", then unzip the file.

3. Navigate to the "res/raw" folder and unzip the "raidenlegacy.zip" file.

4. Navigate to the "roms" folder, then continue by following the Steam Version's instructions above.
