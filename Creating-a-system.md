Make a copy of the Template folder in `data/dbx.proxy/functions/system/template` and name it after your& system

Warning: Do not use capitalization!

## Please modify the following files

~/proxy.mcfunction

Line 2
```mcfunction
execute if score @s proxy matches 1 run function dbx.proxy:system/template/list
```
Line 3
```mcfunction
execute if score @s proxy matches 2.. run function dbx.proxy:system/template/proxies/load
```
~/proxies/load.mcfunction
For this you& must edit the paths for every member

Line 8
```mcfunction
execute if score @s proxy matches 2 run function dbx.proxy:system/systemnamehere/proxies/user1/switch
```
/functions/install.mcfunction
* Add your& system installer to the bottom of this list
```mcfunction
#System Name Here
function dbx.proxy:system/systemnamehere/install
```

come back to this please derpbox