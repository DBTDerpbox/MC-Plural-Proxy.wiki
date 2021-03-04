## Adding members
I suggest deleting all the users from the installer, uninstaller and proxies folder and starting from scratch

Create member ID

_/functions/system/systemname/install.mcfunction_
* **Notice:** you can only have up to 16 characters in an ID!
```mcfunction
#Member Name
team add dbx.p.sysname.id
```
Make sure that you also add all of your(&) members to the uninstaller as well!

_/functions/system/systemname/uninstall.mcfunction_
```mcfunction
#Member Name
team remove dbx.p.sysname.id
```
Now, set up your(&) new member in the proxies folder

* Create a new folder with the member name as the folder name

* Create `switch.mcfunction` inside that folder

_/functions/system/systemname/proxies/membername/switch.mcfunction_
```mcfunction
##Switch teams
team join dbx.p.sysname.id

##Show message
tellraw @s ["",{"text":"Switched to ","color":"blue"},{"text":"Member Name","color":"aqua"},{"text":" proxy.","color":"blue"}]
```

_/functions/system/systemname/proxies/load.mcfunction_

* Replace `2` with the Member Number
```mcfunction
#Member Name
execute if score @s proxy matches 2 run function dbx.proxy:system/systemnamehere/proxies/membername/switch
```
## Prefixes/Suffixes
**Notice:** All data for this section will be done inside `/functions/system/systemname/install.mcfunction`

The prefix/suffix can be set to either just a string or JSON

For JSON, you(&) can use [MinecraftJson](https://minecraftjson.com/) to generate some JSON data

A prefix appears before your(&) username, and a suffix appears after your(&) username

String
```mcfunction
team modify dbx.p.sysname.id prefix "Member Name | "
```
```mcfunction
team modify dbx.p.sysname.id suffix " ⛏"
```

JSON
```mcfunction
team modify dbx.p.sysname.id prefix {"text":"Member Name | "}
```
```mcfunction
team modify dbx.p.sysname.id suffix {"text":" ⛏"}
```

## Colors
You(&) may set everything to just one color or you may customize your colors using JSON

One color
```mcfunction
team modify dbx.p.sysname.id color gold
```

### Customized
Prefixes/Suffixes can either use built-in minecraft colors or a completely custom color

Built-in
```mcfunction
team modify dbx.p.sysname.id prefix {"text":"Member Name","color":"gold"}
```

Custom (1.16+ only)
```mcfunction
team modify dbx.p.sysname.id prefix {"text":"Member Name","color":"#ADFF86"}
```
Unfortunately, a custom color cannot be used for your(&) username, you(&) can either leave it white or use one of the built-in colors

```mcfunction
team modify dbx.p.sysname.id color gold
```
Next: [Proxy Menu](Proxy-Menu)