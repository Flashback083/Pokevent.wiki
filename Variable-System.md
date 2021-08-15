With Pokevent 3.0 you can create your own calcul system !
Here there is the default file.
```JSON
{
  "varInfos": [
    {
      "name": "Test",
      "calcul": "20 * %pokelevel%"
    }
  ]
}
```
Now lets adding the variable into an event : 
```JSON
    {
      "spec": "Rattata shiny",
      "playerspec": "",
      "cmdInfoList": [
        {
          "cmds": [
            "broadcast %playername% captured a %pokemonname% and win %var:Test",
            "eco add %playername% %var:Test",
            "msgplayer you captured a %pokemonname% and win %var:Test"
          ],
          "chance": 100.0
        }
      ],
      "objectspec": ""
    }
```
Here, i use the placeholder `%var:NAME` with the variable "Test".
<br>So if i capture a Rattata level 10, the player will win 20 * 10 -> 200P$
<br>You can use also somes JS function like that : `Math.floor(Math.random() * (5 - 1 +1)) + 1` (Will take a random number between 1 & 5)
<br>Notice that the random system might not return same value each time its called !