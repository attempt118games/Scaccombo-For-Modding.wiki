Ok, now on to making shop items. It's not that hard, really. It's defined like this:


    Mods.ShopDefine{
        id = (a unique id in quotes),
        name = (a name in quotes),
        description = (a description in quotes)
        cost = (number of materials it costs, not in quotes)
        rarity = (number 1-5, 1 is very common and 5 is ultrarare)
        multiBuy = (false if you want it to be single-use, true for multi-use items like piece tokens)
        unlocked = (true, unless you define requires)
        requires = (id of another shop item in quotes, unneeded if you define unlocked)
        effect = function()
            --This is an example of unlocking a blueprint and recipe while giving piece tokens
            Blueprint.unlock("Blueprint Name") --parentheses are needed here, i will specify when you need parentheses from now on
            Recipes.defs.(Recipe Name).unlocked = true
            Piecetokens = Piecetokens + 15
        end
    end

