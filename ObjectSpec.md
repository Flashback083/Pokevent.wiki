Like PlayerSpec & TrainerSpec, ObjectSpec is a special thing that allow checking things.
<br>(For people who dont know what is pokemon spec, its a way to customize pokemon with args)
<br>MATCH : 
| Spec | Example | Meaning |
| --- | --- | --- |
| isAdvancement:[name] | isAdvancement:pixelmon:legendaries/rayquaza_capture_trigger | Add this in objectspec will execute the cmd is the advancement event is matching |
| date:>[dateinms] | date:>1627422165054 | Will execute the cmd if the date if after to Tue Jul 27 2021 23:42:45  |
| date:<[dateinms] | date:<1627422165054 | Will execute the cmd if the date if before to Tue Jul 27 2021 23:42:45  |
| isBlock:[name] | isBlock:minecraft:log | Add this in objectspec will execute the cmd is the block event is matching with a Log |

<br>APPLY : 
NOT YET