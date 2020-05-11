# Foreword
There is an additional video tutorial [that you can do here](https://youtu.be/ZcoXSqh8gl8) which will give you a much deeper understanding.

# View Component
View Component provides transitions for character states and seamless blending between any number of cameras.

From here on out, 'Character State' refers to actions such as crouching (and standing) and sprinting, etc.

# Initial Setup
* From MoveIt Content, under the ViewComponent folder, duplicate BP_ViewComponent into your project
* Open up the blueprint and change the character reference to your own character and replace the cast node and character references that will have broken. You will need to modify "Begin Play", "Get Character State Cameras", and "Is Character State Active"
* Add this new ViewComponent to your character.

### Get Character State Cameras
In this function you will want to return any cameras belonging to the character that should change when changing character state

### Is Character State Active
The "State" byte is an index into the "Character States" TMap that you can find in the Class Defaults. By default Character state 0 is Crouch and Character state 1 is Sprint. There is an enum ECharacterViewState that corresponds to these states allowing the use of a switch

All you need to do here is tell it which state is active by comparing the requested state active condition to whether the character is in that state. It should be pretty apparent when you look at the existing example.

# Camera Blending

To change cameras no pre-setup is required. Simply call ViewComponent->SetNewCamera to change cameras.

_Note: Blend time is not absolute, it is the blend time IF the camera travels the exact distance given in CameraSettingsDistanceScalar_

A nice generic smooth curve is provided to use with camera blends named C_ViewComponent

# States that change capsule size and location

This is advanced usage, see how to use it by opening AMICharacter::OnStartCrouch() and AMICharacter::OnEndCrouch()