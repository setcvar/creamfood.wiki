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