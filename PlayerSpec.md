For this plugin, i decided to create a PlayerSpec system, its like the pokemon one but for player !
<br>(For people who dont know what is pokemon spec, its a way to customize pokemon with args, for my player example, its like a check if a condition match with what you want)
<br>MATCH : 
| Spec | Example | Meaning |
| --- | --- | --- |
| uuid:[UUID] | uuid:79568a0e-ef4a-4e23-8fc0-934b83898d41 | Add this in playerspec config to execute the cmd only if the player UUID match with the one you want! |
| name:[NAME] | name:Flashback083 | Will execute the cmd if the player name match with the one specified |
| perm:[PERM] | perm:this.permission | Will execute the cmd if the player have the permission, can be used multiple times to check multiple permission. Add a `!` before the perm will return prevent the cmd to be executed if the player have the permission |
| dim:X | dim:0 | Will execute if the player is in the dimension 0 |
| dimname:[NAME] | dimname:world | Will execute if the player is in the world called "world" |
| biomename:[NAME] | biomename:Plains | Will execute if the player is in the biome called "Plains". For space name use "_" |
| haveMoney:[MONEY] | haveMoney:5000 | Will execute if the player have at least 5000P$ |
| haveMoney:<[MONEY] | haveMoney:<2000 | Will execute if the player have at less  than 2000P$ |
| helditem:[itemid] | helditem:minecraft:dirt | Will execute if the player have in the hand a dirt |
| scoreFromObjective:[objectiveName] | scoreFromObjective:DummyObj | Will execute if the player have enough points into that scoreboard objective |
| isInLShowdownBattle | isInLShowdownBattle | Will execute if the player is in a [PixelmonShowdown battle](https://github.com/landonjw/PixelmonShowdown) |
| posX:X | posX:<10 | Will execute if the player is in the position X less than 10 |
| posY:X | posY:20 | Will execute if the player is in the position Y = 20 |
| posZ:X | posZ:>50 | Will execute if the player is in the position Z is greater than 50 |


<br>APPLY : 
| Spec | Example | Meaning |
| --- | --- | --- |
| changeMoney:[Money] | changeMoney:5 | Add 5 P$ to the player bank |
| decrStack:[Quantity] | decrStack:3 | Remove 3 of the current itemstack player have in the hand |