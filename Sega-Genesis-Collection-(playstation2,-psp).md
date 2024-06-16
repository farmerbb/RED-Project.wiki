Use offzip.exe to deflate the compressed roms contained in 0CLASSIC folder in the game iso.

Details in the thread below:

https://gamebanana.com/tuts/12861

Alternatively, use quickbms with the following script which will cleanly extract and decompress
a rom file from the specified .SR archive found in the ISO:

```
# Extract Genesis rom files from .SR archives found in
# Sega Genesis Collection for ps2 and PSP
# These are stored in the 0CLASSIC folder inside the ISO

comtype zlib

getct HEADER string 0x0a
string ELEMENTS S HEADER FILES DUMMY START_OFF

for i = 0 < FILES
    getct ENTRY string 0x0a
    string ELEMENTS S ENTRY OFFSET SIZE CHANNELS FREQUENCY BITS NAME
    
    set EXT extension NAME
    if EXT == "QZ"
        math OFFSET + START_OFF
        
        # Read decompressed size
        goto OFFSET
        get DECOMPRESSED_SIZE long
        
        math OFFSET + 4  # Skip the 4-byte decompressed size header
        math ZSIZE = SIZE
        math ZSIZE -= 4  # Adjust ZSIZE to account for the skipped header
        
        string NAME -= ".68k.QZ"
        string NAME += ".bin"
        
        clog NAME OFFSET ZSIZE DECOMPRESSED_SIZE
    endif
next i
```