The SNK 40th ANNIVERSARY COLLECTION contains various SNK games released through the years. The collection can be purchased on Steam [here](https://store.steampowered.com/app/865940/SNK_40th_ANNIVERSARY_COLLECTION/).

This tool does not seem to extract TNK III, Bermuda Triangle, Psycho Soldier, World Wars, Paddle Mania, Baseball Stars.

## ROM Extraction Instructions

1. Download the game-extraction-toolbox scripts from here https://github.com/shawngmc/game-extraction-toolbox

2. Run the toolbox.py script like so:

`python toolbox.py tasks extract --srcdir "your game directory here" --destdir "your output folder here" --task snk40`

Relpace the srcdir parameter with the location that your collection is installed to, and the destdir parameter with the location you'd like the ROMs to save to.

## Output files and caveats

To get the details about what the script extracts, run `python toolbox.py tasks details --task snk40`

This information is taken directly from the game-extraction-toolbox script.

Game                                         | System     | Filename           | Notes                                                                                                        
---------------------------------------------|---------------|--------------------|-------------                                                                                              
Alpha Mission                         | NES        | ASO.nes              |                                                                                                                   
Alpha Mission                         | NES        | ASO_jp.nes           |                                                                                                                   
Athena                                | NES        | Athena.nes           |                                                                                                                   
Athena                                | NES        | Athena_jp.nes        |                                                                                                                   
Crystalis                             | NES        | Crystalis.nes        |                                                                                                                   
Crystalis                             | NES        | Crystalis_jp.nes     |                                                                                                                   
Guerrilla War                         | NES        | GuerrillaWar.nes     |                                                                                                                   
Guerrilla War                         | NES        | GuerrillaWar_jp.nes  |                                                                                                                   
Ikari Warriors                        | NES        | Ikari.nes            |                                                                                                                   
Ikari Warriors                        | NES        | Ikari_jp.nes         |                                                                                                                   
Ikari II: Victory Road                | NES        | Ikari2.nes           |                                                                                                                   
Ikari II: Victory Road                | NES        | Ikari2_jp.nes        |                                                                                                                   
Ikari III: The Rescue                 | NES        | Ikari3.nes           |                                                                                                                   
Ikari III: The Rescue                 | NES        | Ikari3_jp.nes        |                                                                                                                   
P.O.W                                 | NES        | POW.nes              |                                                                                                                   
P.O.W                                 | NES        | POW_jp.nes           |                                                                                                                   
Beast Busters                         | Arcade     | bbusters.zip         | (3)                                                                                                               
Beast Busters                         | Arcade     | bbustersj.zip        | (3)                                                                                                               
Beast Busters                         | Arcade     | bbustersu.zip        | (3)                                                                                                               
Search and Rescue                     | Arcade     | searchar.zip         |                                                                                                                   
Search and Rescue                     | Arcade     | searcharj.zip        |                                                                                                                   
Search and Rescue                     | Arcade     | searcharu.zip        |                                                                                                                   
Iron Tank                             | Arcade     | IronTank.nes         |                                                                                                                   
Iron Tank                             | Arcade     | IronTank_jp.nes      |                                                                                                                   
Prehistoric Isle                      | Arcade     | gensitou.zip         |                                                                                                                   
Prehistoric Isle                      | Arcade     | prehisle.zip         |                                                                                                                   
Prehistoric Isle                      | Arcade     | prehisleu.zip        |                                                                                                                   
Street Smart                          | Arcade     | streetsm.zip         |                                                                                                                   
Street Smart                          | Arcade     | streetsm1.zip        |                                                                                                                   
Street Smart                          | Arcade     | streetsmj.zip        |                                                                                                                   
Street Smart                          | Arcade     | streetsmw.zip        |                                                                                                                   
Ikari III: The Rescue                 | Arcade     | ikari3.zip           |                                                                                                                   
Ikari III: The Rescue                 | Arcade     | ikari3j.zip          |                                                                                                                   
Ikari III: The Rescue                 | Arcade     | ikari3k.zip          |                                                                                                                   
Ikari III: The Rescue                 | Arcade     | ikari3u.zip          |                                                                                                                   
P.O.W                                 | Arcade     | pow.zip              |                                                                                                                   
P.O.W                                 | Arcade     | powj.zip             |                                                                                                                   
Vanguard                              | Arcade     | vanguard.zip         |                                                                                                                   
Vanguard                              | Arcade     | vanguardc.zip        |                                                                                                                   
Vanguard                              | Arcade     | vanguardj.zip        |                                                                                                                   
Chopper I                             | Arcade     | chopperb.zip         |                                                                                                                   
Chopper I                             | Arcade     | legofair.zip         | (3)                                                                                                               
Fantasy                               | Arcade     | fantasyj.zip         |                                                                                                                   
Fantasy                               | Arcade     | fantasyu.zip         |                                                                                                                   
Time Soldiers                         | Arcade     | btlfield.zip         | (3)                                                                                                               
Time Soldiers                         | Arcade     | timesold.zip         | (3)                                                                                                               
Munch Mobile (Joyful Road)            | Arcade     | joyfulr.zip          |                                                                                                                   
Munch Mobile (Joyful Road)            | Arcade     | mnchmobl.zip         |                                                                                                                   
Sasuke vs. Commander                  | Arcade     | sasuke.zip           |                                                                                                                   
Ozma Wars                             | Arcade     | ozmawars.zip         | (2)                                                                                                               
Paddle Mania                          | Arcade     | paddlema.zip         | (2)                                                                                                               
ASO ArmoredScrumObject                | Arcade     | N/A                  | (1)                                                                                                               
Guerilla War                          | Arcade     | N/A                  | (1)                                                                                                               
Psycho Soldier                        | Arcade     | N/A                  | (1)                                                                                                               
TNKIII                                | Arcade     | N/A                  | (1)                                                                                                               
Ikari I                               | Arcade     | N/A                  | (1)                                                                                                               
Ikari 2 Victory Road                  | Arcade     | N/A                  | (1)                                                                                                               
Bermuda Triangle / World Wars         | Arcade     | N/A                  | (1)                                                                                                               
MarvinsMaze                           | Arcade     | N/A                  | (1)                                                                                                               
Athena                                | Arcade     | N/A                  | (1)

(1) This is not extracted as there are missing files, such as Missing PROMs.

(2) This is playable, but is a bad dump or has a bad CRC.

(3) This requires MAME 0.139 to play. 
