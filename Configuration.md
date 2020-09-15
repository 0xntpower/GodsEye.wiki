# Configuration
GodsEye has two configuration files, the checks.yml file, and the config.yml file, this section will focus on the checks.yml file since the config.yml file is pretty self-explanatory and simple to use


## checks.yml
As its name suggests, the checks.yml is the file where you configure GodsEye's checks and detections(also known as check-types), the checks configuration have a pretty simple and repetitive structure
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

### Check: Enabled/Disabled
You can use this setting to either Enable or Disable this whole check

### Max violations: X