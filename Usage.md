#### Setup

  ### Install & Configure

  - Standard Plugin installation; Upload .phar file (or .zip if you have latest devtools installed), restart the server, go to  folder plugins/Festival;

  - Edit config.yml; set the defaults for options, default area flags and the default area flags for specific worlds.
  
  - ##### Read the config comments carefully about how the flags work!
  
  
  ### Updates
  Updates can be downloaded from the [Poggit Festival page](https://poggit.pmmp.io/ci/genboy/Festival/) and from [the Festival repo release page](https://github.com/genboy/Festival/releases) @ [Github](https://github.com/genboy/Festival)
  ##### !Before update always copy your config.yml and areas.json files to a save place, with this you can revert your  festival area setup.
 
  #### Create area
  - First command '/fe pos1' and tab a block for position 1
  - then command '/fe pos2' and ab a block to set position 2 

These are the endpoints of the area longest diagonal.

	 /fe pos1

	 /fe pos2


  Then name/save the selected area

	/fe create <AREANAME>  

  Now the area is ready to use
  
  You might want to set or edit the area description line, or make it empty to hide it.
  
    /fe desc <AREANAME> <description>


  #### Set area flags 
  
  Festival v1.0.1-11 introduced a fast toggle for flags:
  
      /fe <god/build/touch/effects/drop/msg/pass/perms> <AREANAME>

  
  Area flag defaults are set in the config.yml; server defaults and world specific flag defaults. 
  The basic command to control area flags:
  
	  /fe flag(f) <AREANAME> <god/build/touch/effects/drop/msg/pass/perms> <true/false>
  
  Area flag listing
  
      /fe flag <AREANAME> list
  
  
  #### Position info
	
	/fe here

  #### List all area's
	
	/fe list

  #### Teleport to area
	
	/fe tp <AREANAME>
  
  #### Set description
		
	/fe desc <AREANAME> <DESCRIPTION>
  
  #### Manage  whitelist
	
    /fe whitelist <AREANAME> <add/list/remove(del,delete)> <PLAYERNAME>
  
  #### Delete an area
	
	/fe delete(del,remove) <AREANAME> 

  #### Area event commands

    /fe command <AREANAME> <add/list/edit/event*/del> <COMMANDID> <COMMANDSTRING/enter*/leave*/center*> 
 
    To add a command you need at least;
      - an areaname, 
      - an unique id for the command 
      - make sure the command works! (when you are op). 
	
  #### Add a command:

	/fe command <AREANAME> add <COMMANDID> <COMMANDSTRING>

 	  'add' is the default for attaching a command on the 'enter' event. 
	  Using 'enter', 'center' or 'leave' instead of 'add' attaches the new command to 
	  the given eventtype: i.e. /fe command <areaname> center <commandid> <commandstring>

  #### List area commands:
	
	/fe command <AREANAME> list
		
  #### Edit command:
	
	/fe command <AREANAME> edit <COMMANDID> <COMMANDSTRING>
	
  #### Change command event:
	
	/fe command <AREANAME> event <COMMANDID> <enter/center/leave>
		
  #### Remove command:
	
	/fe command <AREANAME> del <COMMANDID>


