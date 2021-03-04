## Creating a system folder

Make a copy of the Template folder in `data/dbx.proxy/functions/system/template` and name it after your(&) system

**Warning:** Do not use capitalization!

## Modifying Files

_/functions/system/systemname/proxy.mcfunction_

Line 2
```mcfunction
execute if score @s proxy matches 1 run function dbx.proxy:system/template/list
```
Line 3
```mcfunction
execute if score @s proxy matches 2.. run function dbx.proxy:system/template/proxies/load
```
_/functions/system/systemname/proxies/load.mcfunction_

* For this you(&) must edit the paths for every member

Line 8
```mcfunction
execute if score @s proxy matches 2 run function dbx.proxy:system/systemnamehere/proxies/user1/switch
```
_/functions/install.mcfunction_
* Add your(&) system installer to this list
```mcfunction
#System Name Here
function dbx.proxy:system/systemnamehere/install
```
_/functions/loadtags.mcfunction_

* Add your(&) username to this list
```mcfunction
#System Name Here
tag @s[name=UsernameGoesHere] add dbx.p.sysname
```
_/functions/proxycheck.mcfunction_

* Add your(&) system to this list
```mcfunction
#System Name Here
execute as @s[tag=dbx.p.sysname] run function dbx.proxy:system/systemnamehere/proxy
```

Next: [Adding Members](Member-list)