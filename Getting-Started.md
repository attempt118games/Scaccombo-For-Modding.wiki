Alright. First, you're going to want to download Love2D. Scaccombo runs on version 11.4, but any version is fine. [Download Love2D here.](https://love2d.org)
For coding, I recommend [VSCode/VSCodium](https://code.visualstudio.com) with the Lua extension (by sumneko) and the Love2D Made Easy extension (by Mark Wiemer), but Notepad or any simple text editor is fine.
After you've downloaded Love2D and a text editor of your choice, next you need the Scaccombo For Modding zip. Just download the code in the repository and you should be fine.

To test your mod for Windows, drag your mod folder onto love.exe.
To test your mod for Mac, run 
    !/bin/bash exec /Applications/love.app/Contents/MacOS/love "/home/path/to/mod/folder"
To test your mod for Linux, run
    love /home/path/to/mod/folder

I added a debug mode for convenience. Press 1 at any point in the game to start debug mode.
DEBUG MODE CONTROLS:
* Press [M] during a round for an instant checkmate
* Hold [P] at any time to get, like, a lot of materials and piece tokens
* Press [R] at any time to reroll the next boss

NOTE that when adding a modded item, it is typically put in mod.lua unless specified otherwise.