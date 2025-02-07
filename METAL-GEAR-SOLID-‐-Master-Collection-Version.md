**METAL GEAR SOLID - Master Collection Version** contains all regional variants of Metal Gear Solid 1 (revision 0), Metal Gear Solid: Integral, as well as Metal Gear Solid: VR Missions/Special Missions for the original PlayStation. The collection can be purchased on Steam [here](https://store.steampowered.com/app/2131630/METAL_GEAR_SOLID__Master_Collection_Version/).

All of the games that come in this collection can be extracted. 

## ROM Extraction Instructions

1. Download and install .NET Core from https://dotnet.microsoft.com/download

2. Download MArchiveBatchTool from one of these links:

* [Windows](https://github.com/farmerbb/RED-Project/releases/download/tools/MArchiveBatchTool-win-x64.zip)
* [Linux](https://github.com/farmerbb/RED-Project/releases/download/tools/MArchiveBatchTool-linux-x64.zip)

3. Extract the zip file and copy alldata.bin and alldata.psb.m from your Metal Gear Solid install into the extracted directory.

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

```
Additional discussion can be found here: https://github.com/farmerbb/RED-Project/issues/122