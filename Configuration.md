<p align="center">

<img src="https://raw.githubusercontent.com/MarkehMe/FactionsWarps/master/media/factionswarps.png?1">
<br>
<a href="Commands">Commands</a> | <a href="Permissions">Permissions</a> | <b>Configuration</b> 
<br><br>
<i>Powerful</i> warps inside of Factions.
<br><br>
This plugin adds faction-based warps!
<br>


</p>

# Configuration

You can find the configuration file in plugins/FactionsWarps/config.json - this is a JSON Syntax so ensure you run it through a JSON lint check before having it execute on your server.

```javascript

{
  // Enabled metrics to MCStats.org
  "metrics": true,

  // Minimum rank to manage warps 
  "minimumManage": "OFFICER",

  // Minimum rank to list warps 
  "minimumList": "RECRUIT",

  // Minimum rank to use warps 
  "minimumUse": "RECRUIT",

  // Must the warp be in their territory? 
  "mustBeInTerritory": true,

  // How many seconds must they wait before they teleport (and not move)
  "secondsWarmup": 3,

  // How many seconds must the way to cool down
  "secondsCooldown": 5,

  // Make cooldowns lenient. Allow teleporting if less than 900ms remaining 
  "secondsLenient": true,

  // Distance they must be from enemies to use  
  "distanceFromEnemiesMinimum": 5.0,

  // Ignore the distance rule if in own territory 
  "distanceFromEnemiesIgnoreInOwn": true
}
```