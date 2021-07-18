The **Arcade Game Series** is a collection of four standalone arcade games released on Steam by Namco.  Dig Dug, Galaga, and Pac-Man (together known as the 3-in-1 Pack) can be purchased on Steam [here](https://store.steampowered.com/sub/90320/) and can be extracted for play using MAME.  Ms-Pac Man is also available for purchase on Steam, but a usable ROM cannot be extracted from it at this time.

## ROM Extraction Instructions

These instructions are for a Debian-based Linux distro.  For Windows, follow these instructions using WSL.

1. Install any prerequisites required to run the extraction scripts:

```
sudo apt update
sudo apt install wget zip
```

2. Download the Arcade Game Series extraction script:

```
wget https://raw.githubusercontent.com/farmerbb/RED-Project/master/ROM%20Extraction/namco-ags-extract.sh
chmod +x ./namco-ags-extract.sh
```

3. Run the extraction script:

```
./arcade1up-extract.sh <path-to-dll-file>
```

(where `<path-to-dll-file>` is the path to either `Release_0.dll`, `Release_1.dll`, or `Release_3.dll`, which can be found in the "Plugins" folder inside each Arcade Game Series data folder in your Steam installation.

The extracted ROMs will be available in the same directory that you ran the script in.

## Notes

* Ms. Pac-Man cannot be extracted in a playable state at this time.  If you wish to extract this game anyway, run the script with the `-a` parameter at the end.

## List of Extractable Games

### Arcade

* Dig Dug (revision 1)
* Galaga
* Pac-Man