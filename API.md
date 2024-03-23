# Using the API

The functions of this script allow customizing statistics on an item.     
**However, it's important to understand some concepts before using it.**

## Source

You can apply statistic enhancements to items that will display on the same line as the statistic.   
When applying a statistic, you must specify a **source**.  

The source represents the origin of the enhancement.   
This allows for better storage of enhancements for management.  
It's pretty much the same concept as **storage types** in **SkRPG**.  

## Display


You have the option to change the appearance of the enhancement displayed in the lore.   
When applying an enhancement, you can specify a display of your choice.

Some visual examples:  
[![JhAZpB1.png](https://iili.io/JhAZpB1.png)](https://freeimage.host/fr)
[![JhAZbLP.png](https://iili.io/JhAZbLP.png)](https://freeimage.host/fr)
[![JhAZDhB.png](https://iili.io/JhAZDhB.png)](https://freeimage.host/fr)
[![JhAmz3F.png](https://iili.io/JhAmz3F.png)](https://freeimage.host/fr)

## ⚠ **IMPORTANT !**  
The functions for applying statistics or enhancements do not directly modify the item in the function, but return it:

Do **NOT** do this ❌ `skRPGItemsAddonSetStat(tool of player, "defense", 20)`  
Do **THIS** instead ✅ `set tool of player to skRPGItemsAddonSetStat(tool of player, "defense", 20)`

Do **NOT** use the same display for different sources ! 

# Functions

## ▪ Set a statistic 
**Function**: skRPGItemsAddonSetStat  
_Sets an amount of a statistic to the provided item._
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|item|item|The item targeted by the function|
|stat|string|Statistic to target|
|amount|integer|Amount to set|

## ▪ Remove an amount from a statistic  
**Function**: skRPGItemsAddonRemoveStatAmount  
_Removes an amount from a statistic of an item_  
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|item|item|The item targeted by the function|
|stat|string|Statistic to target|
|amount|integer|Amount to remove|

## ▪ Remove a statistic 
**Function**: skRPGItemsAddonRemoveStat  
_Removes an statistic from your item completely_  
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|item|item|The item targeted by the function|
|stat|string|Statistic to remove|

## ▪ Upgrade a statistic by amount
**Function**: skRPGItemsAddonUpgradeStat  
_Upgrades a statistic by an amount, with a source and a display_  
_You can use {v} as a placeholder for the statistic amount in "display" argument_  
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|item|item|The item targeted by the function|
|stat|string|Statistic to upgrade|
|amount|integer|Amount of the upgrade|
|display|string|Display of the upgrade|
|source|string|Where to store the upgrade|

`Example: set tool of player to skRPGItemsAddonUpgradeStat(tool of player, "defense", 10, "&6({v})", "custom-source")`

This will be the result of the example:  
[![JhRvqba.png](https://iili.io/JhRvqba.png)](https://freeimage.host/fr)

Enhancing a statistic updates its amount to be the total of all enhancements.  
So in this example, the player gets +30 defense, with +10 coming from the upgrade.    
The other 20 being the base amount of the statistic.  

Accumulating enhancements from different sources displays them separately, as shown in this example:
[![JhRtpzQ.md.png](https://iili.io/JhRtpzQ.md.png)](https://freeimage.host/i/JhRtpzQ)  

Please look [here](https://github.com/Palgia/SkRPGItemsAddon/wiki/API#-important-) to know what to do and what not to do with upgrades

## ▪ Reduce an upgrade
**Function**: skRPGItemsAddonRemoveUpgradeAmount  
_Reduce the amount of an upgrade_  
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|item|item|The item targeted by the function|
|stat|string|Statistic where the amount should be removed|
|amount|integer|Amount to remove|
|source|string|Where to check the upgrade|

## ▪ Delete an upgrade
**Function**: skRPGItemsAddonRemoveUpgrade  
_Completely removes an enhancement_  
| Arguments (in order)   | Type | Description  |
|-----------------------|------|--------------|
|item|item|The item targeted by the function|
|stat|string|Statistic where the amount should be removed|
|source|string|Where to check the upgrade|