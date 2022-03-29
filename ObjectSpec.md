Like PlayerSpec & TrainerSpec, ObjectSpec is a special thing that allow checking things.
<br>(For people who dont know what is pokemon spec, its a way to customize pokemon with args)
<br>MATCH : 
| Spec | Example | Meaning |
| --- | --- | --- |
| isAdvancement:[name] | isAdvancement:pixelmon:legendaries/rayquaza_capture_trigger | Add this in objectspec will execute the cmd is the advancement event is matching |
| date:>[dateinms] | date:>1627422165054 | Will execute the cmd if the date if after to Tue Jul 27 2021 23:42:45  |
| date:<[dateinms] | date:<1627422165054 | Will execute the cmd if the date if before to Tue Jul 27 2021 23:42:45  |
| isBlock:[name] | isBlock:minecraft:log | Will execute the cmd if the block event is matching with a Log |
| dayofweek:[name] | dayofweek:Monday | Will execute the cmd only if its Monday |
| isItemID:[name] | isItemID:minecraft:dirt | Will execute the cmd only if the itemstack concerned by the event is a dirt (can be the player hand item) |
| isItemDisplayName:[name] | isItemDisplayName:§bMayo_Love | Will execute the cmd only if the itemstack concerned by the event has "&bMayo Love" as display name (can be the player hand item) |
| isItemQuantity:[quantity] | isItemQuantity:20 | Will execute the cmd only if the quantity of the itemstack concerned by the event is equals or more than 20 (can be the player hand item) |
| isItemQuantity:<[quantity] | isItemQuantity:<15 | Will execute the cmd only if the quantity of the itemstack concerned by the event is less than 15 (can be the player hand item) |
| PvPResult:[win/lose] | PvPResult:win | Will execute the cmd only if player win a pokemon pvp battle |
| isCommandName:[name] | isCommandName:ivs | Will execute the cmd if player execute the /ivs command |
| isSpongeCommandName:[name] | isSpongeCommandName:showdown | Will execute the cmd if player execute the /showdown command |
| -nogui | -nogui | Will execute the cmd after the gui is closed on somes pixelmon events |
| ReceiveType:[name] | ReceiveType:Starter | Will execute the cmd if the received type is from starter selection (others are : Christmas, Command, Evolution, Fossil, PokeBall, Starter, SelectPokemon, Trade, Custom) |

<br>APPLY : 
NOT YET