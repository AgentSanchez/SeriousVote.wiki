
`/vote` Permission: `seriousvote.commands.vote`  
This command shows a list of configurable voting sites. Also shows player his vote streak / total votes,
but it will be updated and eventually configurable.  
   
`/givevote` Permission: `seriousvote.commands.admin.give`  
This command lets an admin give a player a vote manually  
   
`/svreload` Permission: `seriousvote.commands.admin.reload`  
This command reloads the configs, so you don’t have to restart the server every time you change them.  
   
`/checkvote` Permission: `seriousvote.commands.admin.check`  
This command checks the vote record of a player. Need to have a database module enabled.
   
`/svversion` Permission: `seriousvote.commands.admin.version`  
This command retrieves version information useful for troubleshooting.   
   
`/svresetall` Permission: `seriousvote.commands.admin.resetallvotes`  
This command resets all player votes to 0. Sprees remain intact
   
`svmigratefromonline` Permission: `seriousvote.commands.admin.super.migratefromonline`   
This command is only to be used if you are running in offline mode!!! It will turn all UUIDs into usernames.  
     
`/svswapid` Permission: `seriousvote.commands.admin.changeplayerid`
This command is used to change a player's ID in the system. Whether that be name-to-name, id-to-name, name-to-id, or id-to-id.  

`/svdumpsql` Permission: `seriousvote.commands.admin.dumpsql`   
 This command is used to dump all the player data from an sql database into a csv file in the config folder. It also prints some information.      

`/svdebug` Permission: `seriousvote.commands.admin.debug`   
This command enables debug mode, see all the messages.      

`/setvote` Permission: `seriousvote.commands.admin.setplayervotes`   
This command sets the total votes of a player to a given number. It uses 3 arguments: username, quantity, true/false if you want this to apply to the offline cached votes.    
     
`/svmetrics` Permission: `seriousvote.commands.admin.setplayervotes`    
This command toggles the metrics collection (Disabled in version 4.9.1)