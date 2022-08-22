### You'll need some basic Lua knowledge, even without it, you're welcome to make plugins

### You can skip to the end of the page if you want to know how to do it without a tutorial, it is mostly just for newbies

First make a table:
```lua
local himom = {}
```

Then, you add a 'Name' and 'Properties', like this:
```lua
local himom = {}
himom.Name = 'hidad'
himom.Properties = {}
```

if you prefer to do it inside the brackets:
```lua
local himom = {Name = 'hidad', Properties = {}}
```

Then add a 'alias', 'needs_player' and 'func' to the 'Properties' table (do it with the way you like):
```lua
local himom = {}
himom.Name = 'hidad'
himom.Properties = {
    ['alias'] = {'himom'},
    ['needs_player'] = false,
    ['func'] = function (imtable)
    print(imtable.text)
    end
}
```

And you're done! :)
Now, if you dont know much about Lua, im gonna explain everything,

`['alias'] = {'himom'}` an alias is just an shortcut, like calling a friend a nickname instead of their real name

`['needs_player'] = false` you can make it true if you want, won't go really in depth of it because you can just look at the source, but in very simple terms, if you make it true then 'imtable' will have 3 variables inside of it, 'playernames'; 'playerobjects' and 'text', if false, then only 'text' will be on imtable

`['func']` is the function that will be called when someone uses the command 'hidad'

`imtable` is the argument (or variable if you want to think of it like that) that will be passed when the function is called, already explained it on the needs_player, you can look at the source file too (main)