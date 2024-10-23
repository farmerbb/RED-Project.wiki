**Sega Mega Drive & Genesis Classics** contains 58 classic titles developed and/or published by Sega for the Sega Genesis (also known as the Sega Mega Drive).  The collection can be purchased on Steam [here](https://store.steampowered.com/bundle/13945/SEGA_Mega_Drive_and_Genesis_Classics/).

This collection contains two separate, mostly overlapping, sets of ROMs.  One set is contained in a folder on-disk, readily available to play in a third-party emulator.  The other set requires a third-party tool to extract the ROMs out of their proprietary containers.  Each set contains ROM variants not present in the other set.

This collection was also released on disc in Europe in 4 volumes ([volume 1](https://segaretro.org/Sega_Mega_Drive_Classic_Collection_Volume_1), [volume 2](https://segaretro.org/Sega_Mega_Drive_Classic_Collection_Volume_2), [volume 3](https://segaretro.org/Sega_Mega_Drive_Classic_Collection_Volume_3), [volume 4](https://segaretro.org/Sega_Mega_Drive_Classic_Collection_Volume_4)), and altogether in the US and Europe under the name [Sega Mega Drive/Genesis Classic Collection Gold Edition](https://segaretro.org/Sega_Mega_Drive_Classic_Collection_Gold_Edition). For the Classis Gold Edition you may need to use [QuickBMS](https://aluigi.altervista.org/quickbms.htm) to extract the PAK files instead of PscdPack, as described on [pcgamingwiki](https://www.pcgamingwiki.com/wiki/Sega_Mega_Drive_and_Genesis_Classics).

## ROM Extraction Instructions

### Preliminary steps for Disc version

1. The largest executable on the disc (`SCCGE.exe` for the US version) can be extracted in a temporary directory with [7z](https://www.7-zip.org/), for example `7z.exe x \path\to\SCCGE.exe` on Windows, or `7z x /path/to/SCCGE.exe` on Linux or macOS.

2. This will unpack PDF manuals under the `manuals` directory, and a number of PAK files under `data/Volume*` sub-directories.

### Set 1 (Uncompressed ROMs)

1. Copy the "uncompressed ROMs" folder inside your Sega Genesis Classics install to a location elsewhere on your hard drive.

2. _(optional)_ Change the file extension of all files ending with `.68K` and `.SGD` to end with `.bin` instead.

### Set 2 (PAK Files)

1. Download [PscdPack](https://github.com/GMMan/PscdPack/releases/download/v1.0r3/PscdPack.exe) and open the application.

2. For each `.pak` file inside the "data" directory of your Sega Genesis Classics install, do the following:

* Press the "New/Open" button and select the `.pak` file you want to extract.

* Press the "Extract ROM" button and save the ROM in a directory of your choosing.

**NOTE:** In order to save time, you may wish to extract only the ROM variants that are exclusive to Set 2.  See the "ROMs Exclusive to Set 2" section below.

## Additional Information

### ROMs Exclusive to Set 1

* `BEYONDOA_E.68K` - Beyond Oasis (European Version)
* `MonsterWorld3.SGD` - Wonder Boy in Monster World (Japanese Version)
* `PhantasyStar3_USA.SGD` - Phantasy Star III (Modified US Version)
* `PhantasyStar4.SGD` - Phantasy Star IV (Japanese Version)

### ROMs Exclusive to Set 2

* `g0052.bin` - Phantasy Star III (Original US Version)
* `g0053.bin` - Phantasy Star IV (US Version)
* `g0055.bin` - The Revenge of Shinobi (Revision 01)
* `g9001.bin` - Alien Soldier (Japanese Version)
* `g9007.bin` - Landstalker (European Version)
* `g9008.bin` - Landstalker (French Version)
* `g9009.bin` - Landstalker (German Version)
* `g9010.bin` - Ristar (Japanese Version)
* `g9011.bin` - Streets of Rage 2 (Japanese Version)

### SMD / BIN Duplicates

* `eccojr.smd` in Set 1 is equivalent to `g0015.bin` in Set 2
* `sov.smd` in Set 1 is equivalent to `g0032.bin` in Set 2

## DAT Files

[Download (Set 1)](https://raw.githubusercontent.com/farmerbb/RED-Project/master/DAT%20Files/Sega%20Genesis%20Classics%20(Set%201).dat)

[Download (Set 2)](https://raw.githubusercontent.com/farmerbb/RED-Project/master/DAT%20Files/Sega%20Genesis%20Classics%20(Set%202).dat)