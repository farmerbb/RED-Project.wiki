**Irem Arcade Hits** contains 18 arcade games produced by Irem.  The collection can be purchased on the Mac App Store [here](https://apps.apple.com/us/app/irem-arcade-hits/id448636438).  (Irem Arcade Hits was previously available for Windows as well.)

All 18 games in this compilation can be extracted and run using FinalBurn Neo.

## ROM Extraction Instructions

These instructions are for a Debian-based Linux distro.  For Windows, follow these instructions using WSL.

1. Open up a terminal window inside the folder where you would like to save the files.

2. Install the [Homebrew](https://brew.sh/) package manager using:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

3. Install the required dependencies by running:

```
brew install node wget
```

4. Download the dotemu2mame.js conversion script by running:

```
wget https://gist.githubusercontent.com/cxx/81b9f45eb5b3cb87b4f3783ccdf8894f/raw/5b5e677d2d904071888fe7ea08a83c50ab9ba1cb/dotemu2mame.js
```

4. Run the script using:

```
node dotemu2mame.js /Applications/Irem\ Arcade\ Hits.app/Contents/Resources/Data
```

* The converted games are saved as *.zip files inside your terminal's current directory.