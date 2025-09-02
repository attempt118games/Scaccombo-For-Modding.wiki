To make pieces, open pieces.lua. DO NOT EDIT ANYTHING ABOVE LINE 237 OR BELOW LINE 245. Instead, define your pieces inside said boundaries.
To make a texture for your piece, create a 100x100 or 64x64 image of it (with transparency) and put that in the assets folder of your game. The path should look like this:
/Scaccombo-For-Modding/assets/(piece image).png

Now, on to the fun part: Coding a piece. Pieces are defined like this (again, put this in pieces.lua):
`PieceType.(piece name without spaces) = {
    ingame_desc = {
        name = "(piece name, make sure it's in quotes)",
        desc = {
            "(line 1 of description)",
            "(line 2 of description)",
            "(line 3 of description)"
        }
    }
    imagePath = (path to image in quotes, example is "assets/(piece image).png")
    move = function(piece, selfx, selfy, destx, desty, capturing, board)
        --Put a move function here
    end
end
`

Now, the move function may seem very complex, but I'll keep it simple. If a piece can move to a certain spot, it returns true (returning cancels the rest of the function). Returning false means it cannot be placed at a specific spot. The parameters in the move function are ALWAYS in the same order, so getting selfx and selfy requires defining piece; even if if isn't used. Here is an example move function of a rook. (It can jump over pieces, but if you have a good understanding of Lua you can fix it to not jump). Remember, = means setting but == means comparing.

'
    move = function(piece, selfx, selfy, destx, desty)
        if destx == selfx or desty == selfy then
            return true
        end
        return false
    end
`
To test the piece, you need to define it in a Blueprint or Recipe. I'll show you how to define one of those in later pages.