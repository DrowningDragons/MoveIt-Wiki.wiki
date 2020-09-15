AI need specific settings to work correctly. Some features aren't supported, and the default player movement behaviour isn't (at least without doing custom work on your end).

An AI character should:
* DISABLE `Use Controller Rotation Yaw` (Character)
* ENABLE `Orient Rotation To Movement` (Character Movement Component) OR handle control rotation properly to set the facing direction

### Prior to MoveIt 2.0

There are two AI bugs prior to MoveIt 2.0 where the AI doesn't correctly factor acceleration
* In Character Movement Component set `bUseAccelerationForPaths = true;`
* In MICharacter.cpp Tick function find the line with `IsBotControlled()` and change the whole line to `if ((!GetPlayerState() || IsBotControlled()) && GetLocalRole() == ROLE_Authority && GetCharacterMovement())`