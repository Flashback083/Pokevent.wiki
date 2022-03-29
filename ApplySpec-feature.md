This plugin allow people to run CMD on event but not only that !
<br>Its possible to change somes info of a trainer, player & pokemon !
<br>You just need to change the beginning of the cmd, example : 
<br>`"broadcast %playername% captured/killed a %pokemonname%"` will execute the command by the console
<br>But you can also do : 
<br>`"pokespec shiny"` by doing this, the pokemon concerned by the event will become Shiny ! (You can use any pokemon spec)
<br>And you can also use [playerspec](https://github.com/Flashback083/Pokevent/wiki/PlayerSpec) & [trainerspec](https://github.com/Flashback083/Pokevent/wiki/TrainerSpec) to do same, only on what the plugin add
<br><br>List of others applySpec feature : 
- msgplayer (will send a message to the player directly)
- sout (will print a message in the console)
- cancel (will cancel the event, not all are compatible)
- mysql (will send a SQL query, use it like this : `mysql host database user password SQLCMD`, example : `mysql localhost mydb user pass DELETE * FROM tablename`) 
- discordwh (will send a discord message through webhook, example : `discordwh https://discord.com/api/webhooks/XXX/XXX Hi its my log message!`)
- executefor (will execute a CMD for all players which match with the player spec, example : `executefor perm:group.mod;tell Hi %playername%, Im a mod !`)
- delay (will execute current apply spec with a delay, example : `delay 1m pokespec shiny` will put the pokemon in shiny after 1 minute. h for hour, m for minute, s for second, and just the number for ticks)