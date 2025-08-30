The **Castlevania Anniversary Collection** contains several different Castlevania titles for the Game Boy, NES, SNES and Sega Genesis, as well as various bonus content.  The collection can be purchased on Steam [here](https://store.steampowered.com/app/1018010/Castlevania_Anniversary_Collection/).

All of the games that come in this collection can be extracted.  (The English localization of Kid Dracula, exclusive to the compilation, requires extraction of some additional SRAM data.)

## ROM Extraction Instructions

### Automatic Method (Windows/Wine only)
1. Download and install [.NET Core](https://dotnet.microsoft.com/download).

2. Download [Castlevania Anniversary Collection ROM Extractor](https://archive.org/details/CASTLEVANIA_AC_ROM_EXTRACT).

3. Extract the contents of the .7z archive into the game's directory.

4. Run Extract.bat and wait until the command prompt disappears.

5. Run "Clean.bat" to cleanup the game's directory.

### Manual Method
1. Download and install [.NET Core](https://dotnet.microsoft.com/download).

2. Download MArchiveBatchTool from one of these links:

* [Windows](https://github.com/farmerbb/RED-Project/releases/download/tools/MArchiveBatchTool-win-x64.zip)
* [Linux](https://github.com/farmerbb/RED-Project/releases/download/tools/MArchiveBatchTool-linux-x64.zip)

3. Extract the .zip archive and copy alldata.bin and alldata.psb.m from your Castlevania Anniversary Collection install into the extracted directory.

4. Now, open up a command prompt (or shell) inside the MArchiveBatchTool folder, and run this command:

Windows:
```
MArchiveBatchTool.exe fullunpack --keep alldata.psb.m zlib 25G/xpvTbsb+6 64
```

Linux:
```
./MArchiveBatchTool fullunpack --keep alldata.psb.m zlib 25G/xpvTbsb+6 64
```

5. When finished, the ROMs will be located inside of the "alldata.psb.m_extracted\system\roms" folder.

### Kid Dracula Save Data

In order for Kid Dracula to be playable on standard NES emulators, an additional file containing SRAM data for the game needs to be extracted. Needed only for the manual method, as the automatic one does that step by itself.

1. Download the Swiss File Knife program:

* [Windows](http://stahlworks.com/dev/sfk/sfk.exe)
* [Linux](http://stahlworks.com/dev/sfk/sfk-linux-64.exe)

2. Assuming you've followed the ROM extraction steps above, navigate to the "alldata.psb.m_extracted\073\script" directory and copy the Swiss File Knife program here.

* **Additional step for Linux:** Rename the "sfk-linux-64.exe" file to "sfk" and mark the file as executable.

3. Run the following command:

Windows:
```
sfk.exe filter title_standalone.nut -skipfirst=107 -head=363 +hextobin kid-dracula.sav
```

Linux:
```
./sfk filter title_standalone.nut -skipfirst=107 -head=363 +hextobin kid-dracula.sav
```

4. You will end up with an SRAM save file, "kid-dracula.sav", to use when playing the extracted Kid Dracula ROM.

## DAT File

[Download](https://raw.githubusercontent.com/farmerbb/RED-Project/master/DAT%20Files/Castlevania%20Anniversary%20Collection.dat)