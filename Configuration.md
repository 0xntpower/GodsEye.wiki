GodsEye has two configuration files, the checks.yml file, and the config.yml file, this section will focus on the checks.yml file since the config.yml file is pretty self-explanatory and simple to use


# checks.yml
As its name suggests, the checks.yml is the file where you configure GodsEye's checks and detections(also known as check-types)

### Login checks activation delay: X
This setting should be set to the number of seconds GodsEye needs to wait before starting to check the player after he logged in

### Disabled_Worlds 
[lobbyWorldName, NotherWorldName] Every world in that list will not be checked by GodsEye

## Checks settings
the checks configuration have a pretty simple and repetitive structure
<CheckName>:
  Check: Enabled
  Max violations: X
  Cancel: Enabled
  Cancel violations: X
  TypeA: Enabled
  TypeB: Enabled
  TypeC: Enabled
  TypeD: Enabled
  TypeE: Enabled
  TypeF: Enabled
  Alert violations:
    - 5
    - 13
    - 18
  Kick player: Enabled
  Ban player: Disabled

![check structure](https://i.imgur.com/lCQp6Ck.png)

### Check
You can use this setting to either Enable or Disable this whole check

### Max violations
The max violations decide how many times the player needs to fail the check before GodsEye punishes the player

### Cancel: Enabled/Disabled
The cancel setting decides if GodsEye should cancel actions that are detected as cheating, for example, if a player hits another player from an illegal amount of reach, and the cancel setting is enabled the hit will be canceled and will deal 0 damage if the player runs too fast it would teleport him back...

### Cancel violations
The cancel violations are the number of times the player should fail that checks before starting to cancel the player's actions, this setting is useful to prevent random lag backs if the player failed the because of lag which might rarely happen (normally won't happen but just in case, extra leniency is always good)

### Type/A/B/C/..
Detections(Also known as check-types) you can enable and disable specific detections of the check, this is useful if a check is unstable or maybe even falsing, you will be able to disable the specific detection that falses instead of disabling the whole check

### Alert-violations
This configuration option is used to decide when GodsEye should send alert notification, the numbers in the list are the number of times the player need to fail the check for an alert to be sent

### Kick player
This setting can be set Enabled or Disabled, basically decides if this specific check should kick players when they reach max violations or not kick them at all

### Ban player
This setting can be set Enabled or Disabled, basically decides if this specific check should ban players when they reach max violations or not ban them at all