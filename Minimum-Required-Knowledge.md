# Foreword
This is the minimum required knowledge to use MoveIt!

Examples are always shown in Blueprint but are of course fully accessible with C++

Nothing here is obvious to advanced users. Please read it.

# Input
AddMovementInput is forbidden in MoveIt! - it does not record inputs the way MoveIt! requires. Many movement features wont work and neither will animations.

Instead, use AddForwardMovementInput and AddRightMovementInput - they require no special use, just use them the same way you would use AddMovementInput.

This is the recommended (perhaps required) input setup for MoveIt!:
![AddMovementInput](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/UE4Editor-Win64-DebugGame_2020-01-03_22-19-42.png)

# Character Mesh RelativeLocation.Z
For the Foot IK to work correctly the mesh needs to be placed at a mathematically correct Z relative location. The construction script in BP_MoveItCharacterDemo has this setup for you, just hook it up and hit compile and look at your screen messages (or output log).

The formula is `-CapsuleHalfHeight - 2.4` (this is because CMC keeps the capsule 2.4 units off the ground)

So a capsule half height of 72.0 _requires_ -74.4 RelativeLocation.Z

![RelativeLocZ](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/UE4Editor-Win64-DebugGame_2020-01-03_22-21-25.png)

# CharacterMesh Object Type
Because MoveIt! is a plugin it can not setup collision channels for you. This change is required for ragdoll and physics shot reactions to work correctly.

Go `Edit->Project Settings->Collision` and under "Object Channels" add one called "CharacterMesh" with default set to "Ignore". CharacterMesh should block Pawn. Pawn should overlap CharacterMesh and block PhysicsBody. The rest are up to you.

# Footsteps not working on landscape
Select your landscape and enable "Generate Overlap Events" or footsteps can not play on Landscapes.