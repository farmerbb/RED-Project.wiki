The **Castlevania Advance Collection** contains several different Castlevania titles for the Game Boy Advance and SNES, as well as various bonus content.  The collection can be purchased on Steam [here](https://store.steampowered.com/app/1552550/Castlevania_Advance_Collection/).

All of the games that come in this collection can be extracted.  **Please note that the Game Boy Advance games in this collection have the following issues when run inside a third-party emulator:**

* None of the GBA games have working sound.  This is due to the enhanced audio added as part of this collection, implemented as WMA files instead of emulated audio.
* If using a GBA BIOS, it must be disabled in your emulator in order for the games to boot.

## ROM Extraction Instructions

1. Download and install .NET Core from https://dotnet.microsoft.com/download

2. Download MArchiveBatchTool from one of these links:

* [Windows](https://github.com/farmerbb/RED-Project/releases/download/tools/MArchiveBatchTool-win-x64.zip)
* [Linux](https://github.com/farmerbb/RED-Project/releases/download/tools/MArchiveBatchTool-linux-x64.zip)

3. Extract the zip file and copy alldata.bin and alldata.psb.m from your Castlevania Advance Collection install into the extracted directory.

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

<!--
## DAT File

[Download](https://raw.githubusercontent.com/farmerbb/RED-Project/master/DAT%20Files/Castlevania%20Anniversary%20Collection.dat)
-->