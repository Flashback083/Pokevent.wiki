For this plugin, i decided to create a TrainerSpec system, its like the pokemon one but for trainer !
<br>(For people who dont know what is pokemon spec, its a way to customize pokemon with args, for my trainer example, its like a check if a condition match with what you want)
<br>MATCH : 
| Spec | Example | Meaning |
| --- | --- | --- |
| traineruuid:[UUID] | traineruuid:79568a0e-ef4a-4e23-8fc0-934b83898d41 | Add this in trainerspec config to execute the cmd only if the trainer uuid match with the one you want! |
| trainername:[NAME] | trainername:Flashback083 | Will execute the cmd if the Trainer name match with the one specified |
| lvl:X | lvl:5 | Will execute the cmd if the trainer level equal 5 |
| lvl:>X | lvl:>50 | Will execute the cmd if the trainer level is > to 50 |
| lvl:<X | lvl:<15 | Will execute the cmd if the trainer level is < to 15 |
| trainerdim:X | trainerdim:0 | Will execute if the trainer is in the dimension 0 |
| trainerdimname:[NAME] | trainerdimname:world | Will execute if the trainer is in the world called "world" |
| trainerbiomename:[NAME] | trainerbiomename:Plains | Will execute if the trainer is in the biome called "Plains". For space name use "_" |
| trainerbossmode:X | trainerbossmode:1 | Will execute if the trainer boss mode = 1 |
| encountermode:X | encountermode:1 | Will execute if the trainer encounter mode = 1 |


<br>APPLY : 
| Spec | Example | Meaning |
| --- | --- | --- |
| lvl:X | lvl:5 | Set the trainer level to 5 |
| lvl:+X | lvl:+3 | Add 5 lvl to the trainer |
| lvl:-X | lvl:-2 | Remove 2 lvl the trainer |
| setDead | setDead | Delete the trainer |
| trainerbossmode:X | trainerbossmode:2 | Set bossmode to 2 |
| trainerbossmode:+X | trainerbossmode:+1 | Set bossmode to current bossmode + 1 |
| trainerbossmode:-X | trainerbossmode:-3 | Set bossmode to current bossmode - 3 |
| battleType:X | battleType:Single | Set the trainer battle type to Single (Double is also possible) |