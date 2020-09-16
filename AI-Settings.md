AI need specific settings to work correctly. Some features aren't supported, and the default player movement behaviour isn't (at least without doing custom work on your end).

An AI character should either:
* DISABLE `Use Controller Rotation Yaw` (Character)
* ENABLE `Orient Rotation to Movement` (Character Movement Component)

OR

Handle control rotation properly to set the facing direction - this is most commonly done in AI by using Set Focus or Set Focal Point from AIController. Don't do both, `Orient Rotation to Movement` will stop focal points from working and focal points requires `Use Controller Rotation Yaw`

### Prior to MoveIt 2.0

There are two AI bugs prior to MoveIt 2.0 where the AI doesn't correctly factor acceleration
* In Character Movement Component set `bUseAccelerationForPaths = true;`
* In MICharacter.cpp Tick function find the line with `IsBotControlled()` and change the whole line to `if (!IsPlayerControlled() && GetLocalRole() == ROLE_Authority && GetCharacterMovement())`