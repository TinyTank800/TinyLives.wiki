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