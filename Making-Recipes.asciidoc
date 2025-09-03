Recipes are defined in recipes.lua. I left space in lines 65-71 for modded recipes. They are formatted like this:


 Glorbus = {
     name = "Zorby",
     place = -15,
     sell = 15,
     unlocked = (true if you want to start with it unlocked otherwise false)
     desc = {"The glorbus zorbus gomgorbus" (Desc is unused in-game for now so this is optional)},
     image = "path/to/image.png",
 },

To unlock locked recipes, run Recipes.defs.(Recipe name, in this case Glorbus).unlocked = true