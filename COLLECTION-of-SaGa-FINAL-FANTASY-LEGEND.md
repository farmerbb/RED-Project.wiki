The COLLECTION of SaGa FINAL FANTASY LEGEND collection contains the 3 Saga/Final Fantasy Legend games, in both Japanese and English. The collection can be purchased on Steam [here](https://store.steampowered.com/app/1642620/COLLECTION_of_SaGa_FINAL_FANTASY_LEGEND/).

## ROM Extraction Instructions

1. Download the game-extraction-toolbox scripts from here https://github.com/shawngmc/game-extraction-toolbox

2. Run the toolbox.py script like so:

`python toolbox.py tasks extract --srcdir "your game directory here" --destdir "your output folder here" --task saga`

Relpace the srcdir parameter with the location that your collection is installed to, and the destdir parameter with the location you'd like the ROMs to save to.

## Output files and caveats


To get the details about what the script extracts, run `python toolbox.py tasks details --task saga`

This information is taken directly from the game-extraction-toolbox script.

Game                                                    | Region        | Filename                                                      
--------------------------------------------------------|---------------|----------------------------                                   
Final Fantasy Legend                                    | US            | FinalFantasyLegend.bin                                        
Final Fantasy Legend 2                                  | US            | FinalFantasyLegend2.bin                                       
Final Fantasy Legend 3                                  | US            | FinalFantasyLegend3.bin                                       
SaGa                                                    | Japan         | SaGa.bin                                                      
SaGa 2                                                  | Japan         | SaGa2.bin                                                     
SaGa 3                                                  | Japan         | SaGa3.bin   