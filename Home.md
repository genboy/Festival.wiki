## Festival
![Festival plugin logo large](https://genboy.net/wp-content/uploads/2018/02/festival_plugin_logo.png)
Create a festival with this custom area events plugin for Pocketmine Server 

[![](https://poggit.pmmp.io/shield.state/Festival)](https://poggit.pmmp.io/p/Festival)
[![](https://poggit.pmmp.io/shield.api/Festival)](https://poggit.pmmp.io/p/Festival)
[![](https://poggit.pmmp.io/shield.dl.total/Festival)](https://poggit.pmmp.io/p/Festival)
[![](https://poggit.pmmp.io/shield.dl/Festival)](https://poggit.pmmp.io/p/Festival)

[issues @ github](https://github.com/genboy/Festival/issues) and/or [reviews @ poggit](https://poggit.pmmp.io/p/Festival)


#### Festival Features

**Area**

- Create and manage area’s
  (like WorldGuard/iProtector)

    - Define cuboid area by tapping 2 positions
    - create/delete/list area’s
    - add area description
    - whitelist players for the area
    - tp to an area
    - show area’s info at current position


**Flags**

- Set area flags true means

    - edit: area is save from building/breaking
    - god: players in the area are save in god mode
    - touch: area is save from player interaction with chests/signs etc.
    - effects: player can not keep using effects in the area (v.1.0.5-12)
    - msg: do not display area enter/leave messages 
    - passage: no passage for non-whitelisted players! (previously barrier flag)
    - perms: player permissions are used to determine area command execution (experiment)
    - drop: players can not drop things

    Default & world specific flags in config.yml



**Events & Commands**

- Add commands to area events

    - assign commands to area events
    - enter, center or leave.
    - add/edit/delete area event commands
    - list area commands (ordered by event)
    - change event of area commands



Credits for the area creation and protection code go to iProtector creator [LDX-MCPE](https://github.com/LDX-MCPE) and all [other iProtector devs](https://github.com/LDX-MCPE/iProtector/network).

Copyright [Genboy](https://genboy.net) 2018
