Make a copy of the Template folder in `data/dbx.proxy/functions/system/template` and name it after your system

Warning: Do not use capitalization!

### Please modify the following paths

proxy.mcfunction
```
Line 2: dbx.proxy:system/systemnamehere/list
```
```
Line 4: dbx.proxy:system/systemnamehere/proxies/load
```
proxies/load.mcfunction
For this you must edit the paths for every member
```
Line 8: execute if score @s proxy matches 2 run function dbx.proxy:system/systemnamehere/proxies/user1/switch
```