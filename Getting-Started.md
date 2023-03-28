_Step by step starting guide on Tiny Lives_

_**Make sure to install Tiny Lives to your server and have ran it at least one time.**_

***

# _Step 1_. Set the enabled and main worlds

Inside your **Config.yml** you will see **world-settings:**
These are all the world settings for tiny lives to understand where things happen.

**MAKE SURE THAT THE NAMES ARE EXACT WITH CAPITALS AND ALL**

Make sure to put any worlds that tiny lives should have control over into **enabled-worlds:**
Then make the **main-world:** the world you want players to be sent to or mainly play in.
```YAML
## Settings to do with worlds.
## THESE SETTINGS ARE CASE SENSITIVE SO MAKE SURE YOU USE THE CORRECT CASE!
world-settings:
  #Main world should be set to the world all living players are in or the main survival world.
  main-world: "world"
  ##Enabled worlds. These are the worlds you want affected by the plugin or
  ##Which worlds lives should be taken on death.
  enabled-worlds:
    - "world"
    - "world_nether"
    - "world_the_end"
```
Now that your worlds are setup you can move onto selecting respawn/reset types or disable them.
***

# _Step 2_. Life settings

Again in the **Config.yml** you will find **life-settings:**
These are all the setting that pertain to the player and their lives.

**Per Life Respawn** - Do you want the player to wait per life or just respawn normally.

**Respawn Cooldown** - Should the player take no damage for a small amount of time after respawn.

**Lives** - Number of lives each player should have on start. (Overridden by random lives)

**Random Lives** - Should the number of lives be random. (Will override lives)

**Extra Lives** - Should extra lives be enabled. This will give players the ability to get extra lives from commands and use those instead of normal lives on death.
```YAML
## All settings related to life counts and extra lives.
life-settings:
  per-life-respawn:
    ##How long it takes to respawn per life.
    ##Time in ticks for how long it lasts. Default 1 hour
    enabled: false
    time: 1300
  respawn-cooldown:
    ##Period of no damage after respawn.
    ##Time in ticks for how long it lasts.
    enabled: false
    time: 200
  lives: 6 #Number of lives you want each player to have. Default 3 lives. This also acts as a default max. Can be bypasses with max lives perm.
  random-lives:
    ##Give players random lives on join and after respawns.
    enabled: true
    min-lives: 2
    max-lives: 6
  extra-lives:
    ##Extra Lives. Do you want them on? this makes it so if they gain a life from the give life command they will
    ##Keep that life until they die and it does not take normal life. THEY WILL NOT START WITH EXTRA LIVES!
    ##THEY ONLY CAN GAIN THEM FROM THE COMMAND. Does not reset on resets.
    enabled: false
    max-extra-lives: 2
```
Now that we have set life settings we can move to life types. How lives should be reset or not.

***

# _Step 3_. Respawn/reset types aka life-types

Again in the **Config.yml** you will find **life-types:**
These are all the respawn or reset types you can use or disable.

_**Only one can be used at a time.**_

To disable respawns/resets just set all of them to false.

**All Death** - When a player loses all their lives they must wait the given delay.

**Add Life** - adds one life to all players after delay

**Global Reset** - After the timer everyone will be set to new lives dead or not.
```YAML
## Life types are the different ways lives can be given or reset
## ONLY 1 OF THESE CAN BE ENABLED AT A TIME!
## If none are set to enabled players will never respawn or gain lives unless you use a command.
life-types:
  all-death:
    ## Players will only get to reset when they lose all their lives. (Per Player)
    enabled: false
    delay: 1300 #Delay in ticks between each reset. 20 ticks = 1 sec. Default 17280000(10 Days).
    ##player reset messages for when a player gets all their lives back after all death.
    reset-lives: 3 #The amount of lives given back on reset.
    disable-messages: false
    messages:
      - "&cAll your lives have been reset!"
      - "&eYou now have 3 lives"
  add-lives:
    ## Players will gain a life after a specified amount of time. (Global)
    ## This will add 1 life every time the timer is reached.
    enabled: false
    delay: 1300 #Delay in ticks between each reset. 20 ticks = 1 sec. Default 17280000(10 Days).
    ##Add life Messages for when an add life happens and do you want to disable said messages.
    disable-messages: false
    messages:
      - "&bEveryone has gained a life!"
      - "&eGood job not dying!"
  global-reset:
    ## Players will all be reset back to max lives after specified amount of time. (Global)
    ## Extra lives are not reset on a reset.
    enabled: true
    delay: 1300 #Delay in ticks between each reset. 20 ticks = 1 sec. Default 51840000(30 Days).
    ##Reset broadcast messages for when a reset happens.
    reset-lives: 3 #The amount of lives given back on reset.
    disable-messages: false
    messages:
      - "&cAll lives have been reset!"
      - "&eFor those who survived this reset, Congrats!"
```
Now that those are setup you can now move to death-types:. What to do when all of those lives are lost.

***

# _Step 4_. Death-types

Again in the **Config.yml** you will find **death-types:**
These are all the death options you can use and trigger when a player joins with no lives.

_**Only one can be used at a time and these only trigger on all lives lost or per life cooldown.**_

**Ban Players** - Players will be kicked on join and sent a message.

**Deadman world** - Players will be moved to a separate world.

**Ghost Players** - Playes will be moved into spectator.
```YAML
## Death types are the different ways players can be handled after all lives are lost.
## ONLY 1 OF THESE CAN BE ENABLED AT A TIME!
## If none are set to enabled spectator will be defaulted to on.
death-types:
  ban-players:
    ##Do you want to ban players on all lives lost?
    ##This will only kick them everytime they join until a reset. If you dont have a reset then it will always kick them.
    enabled: false
    kick-message: 'You have lost all your lives. You must now wait for a reset. Next reset in %tinylives_info_day% days.'
  deadman-world:
    ##Enable dead man world? This will make it so when a player dies they go to that
    ##World instead of the main world. On reset they will be moved back.
    ##To make sure this works ban-players must be set false.
    ##MAIN WORLD NEEDS TO BE SET TO THE WORLD THEY ARE IN WHEN ALIVE.
    enabled: true
    deadman-world-name: "world-dead"
    move-message: '&eYou have lost all your lives and are now inside &c&ldeadmans land.'
  ghost-players:
    ## Ghost players is the default way to handle dead players.
    ## This will put any player who is dead into spectator until a reset.
    enabled: false
```
This concludes the editing of Config.yml. You can make any other changes you like right now as well before we move to the next file.

***

# _Step 5_. Setting Life prefix's and colors

Now inside the **Lives.yml.**
Make sure to add a number section for **each** life you have. The config comes setup for 0-6 lives.

### Settings
**Disable Life Prefix's** - Will disable the plugin from changing a player display name to show the prefix.

### Lives
**Endless** - This is used for when someone has tinylives.endless or if you are opped and forgot to disable the permission for yourself. This means you have infinite lives.

**0** - This is used for dead players or people with no lives.

**1-Infinite** - Used for each corresponding life.

### Life settings
**Prefix** - This is the string that gets attached to the players name ex: {3} TinyTank800

**Color** - The color code used for each life. Colors found [here](https://www.digminecraft.com/lists/color_list_pc.php)

**TP** - This is the location each life teleports to on death. Only used if enabled in config.

**Commands** - Commands that get ran on death of that life. These run through console and support [Placeholder Api](https://www.spigotmc.org/resources/placeholderapi.6245/) if you want to do a player use ```%tinylives_player_raw%```

**Start PVP** - Can the player start pvp with others on this life? Only used if enabled in config.

**Fight Back** - Can the player fight back in pvp on this life? Only used if enabled in config.
```YAML
disable-life-prefixs: false
lives:
  endless:
    prefix: '&8*Endless*'
    color: '&8'
    tp:
      x: 100
      y: 100
      z: 100
  '0':
    prefix: '&7*DEAD*'
    color: '&7'
    tp:
      x: 100
      y: 100
      z: 100
  '1':
    prefix: '&7{&c1&7}'
    color: '&c'
    startpvp: true
    fightback: true
    tp:
      x: 200
      y: 200
      z: 200
    commands:
    - say hi
  '2':
    prefix: '&7{&62&7}'
    color: '&6'
    startpvp: true
    fightback: true
    tp:
      x: 300
      y: 300
      z: 300
  '3':
    prefix: '&7{&a3&7}'
    color: '&a'
    startpvp: true
    fightback: true
    tp:
      x: 400
      y: 400
      z: 400
  '4':
    prefix: '&7{&24&7}'
    color: '&a'
    startpvp: true
    fightback: true
    tp:
      x: 400
      y: 400
      z: 400
  '5':
    prefix: '&7{&25&7}'
    color: '&a'
    startpvp: true
    fightback: true
    tp:
      x: 400
      y: 400
      z: 400
  '6':
    prefix: '&7{&26&7}'
    color: '&a'
    startpvp: true
    fightback: true
    tp:
      x: 400
      y: 400
      z: 400
```
Now that you have done all of that you can now restart the server to get the new settings working and then start playing!