## Using effects etc.
- The festival plugin is made to do anything with commands attachted to an area event, any command (unknown plugins and future pmmp commands) can be used.
- The effect flag removes all effects a player has

Example attacht command effect to area:
/fe command arename action cmdid commandstring

areaname = (your area name),
action = enter, center or leave (to add the command on the specific event),
cmdid = (command id ),
commandstring = effect {player} speed 120 10 (or what ever you like commanding

[original issue](https://github.com/genboy/Festival/issues/56)


## Using perms flag

If the perms flag is false (default) all area event commands are executed with OP permissions, providing the option to use any command in combination with players and area's.

If the perms flag is true and the player is not whitelisted the area event command is executed as the player entity (command sender), only the plugin or pmmp function providing the command might be aware of the player (command sender) and possible permissions for the command to execute it, parsed by the Festival area event. 

The perms flag is experimental, things like incorrect perms with Festival area event commands might happen because of many reasons, one is too many conflicts with other plugins, especialy world management and player permission plugins.

Things to keep in mind:
- Festival area's can now filter Area Event Commands on playernames when {player} or @p are used as variable playername
- Festival area's do not have a clue what player is doing what or any data on specific players (yet) except its own permission tree to check for command execution.

It actually just disallows an action if
  - the flags are set and the player is not op or whitelisted,
  - the player has not specific perms (for commands)

The area whitelisting can be overlooked or in combination with the perms flag it seems a bit confusing;
All area whitelisted players have OP perms for area event commands and are not bound to the area restrictions/flags. Unless the new AutoWhitelist config options is off, (new v1.0.5-12 config.yml) Ops creating Festival area's are whitelisted automatically,


[original issue](https://github.com/genboy/Festival/issues/26) 

