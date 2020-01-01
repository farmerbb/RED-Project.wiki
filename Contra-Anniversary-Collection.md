The '''Contra Anniversary Collection''' contains several different Contra titles for the Game Boy, NES, SNES and Sega Genesis, as well as various bonus content.  The collection can be purchased on Steam [https://store.steampowered.com/app/1018020/Contra_Anniversary_Collection/ here].

== ROM Extraction Instructions ==

1. Download and install .NET Core from https://dotnet.microsoft.com/download

2. Download MArchiveBatchTool from one of these links:

* [https://gofile.io/?c=l7hDjo Windows]
* [https://gofile.io/?c=gEKmNR Linux]

3. Extract the zip file and copy alldata.bin and alldata.psb.m from your Contra Anniversary Collection install into the extracted directory.

4. Now, open up a command prompt (or shell) inside the MArchiveBatchTool folder, and run this command:

Windows:
<pre>MArchiveBatchTool.exe fullunpack --keep alldata.psb.m zlib 25G/xpvTbsb+6 64</pre>
Linux:
<pre>./MArchiveBatchTool fullunpack --keep alldata.psb.m zlib 25G/xpvTbsb+6 64</pre>

5. When finished, the ROMs will be located inside of the "alldata.psb.m_extracted\system\roms" folder.

== ROM List ==
{|
|'''Name'''
|'''System'''
|'''Verification'''
|-
|Operation C
|Game Boy	
|''none''
|-
|Operation C (European Version)
|Game Boy
|''none''
|-
|Operation C (Japanese Version)
|Game Boy	
|''none''
|-
|Contra
|NES	
|''none''
|-
|Contra (Japanese Version)
|NES	
|''none''
|-
|Super C
|NES	
|''none''
|-
|Super C (European Version)
|NES	
|''none''
|-
|Super Contra (J)
|NES
|GoodTools
|-
|Contra - Hard Corps (Anniversary Collection)
|Sega Genesis	
|''none''
|-
|Contra - Hard Corps (European Version - Hacked)
|Sega Genesis	
|''none''
|-
|Contra - Hard Corps (European Version)
|Sega Genesis	
|''none''
|-
|Contra - Hard Corps (Japanese Version)
|Sega Genesis	
|''none''
|-
|Contra III - The Alien Wars
|SNES	
|''none''
|-
|Contra III - The Alien Wars (European Version)
|SNES	
|''none''
|-
|Contra III - The Alien Wars (Japanese Version)
|SNES	
|''none''
|-
|}

'''NOTE:''' The arcade version of Contra is not extracted using these instructions.  However, the files are contained inside the game.exe and could, theoretically, be extracted using a hex editor.