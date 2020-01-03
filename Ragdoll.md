# Features
* Semi-accurate network synchronization (more accurate than anything else you will find on marketplace that doesn't replicate horrendous amounts of information)
* Extremely efficient replication
* Get back up animation support

# Setup
Did you know you can transfer physics assets?

1. To get started go to "MoveIt Contents" and duplicate /Character/Mesh/PHAT_Mannequin - Name it whatever you like

2. Open it up. Under "Preview Scene Settings" select your character. The Physics Asset will reopen with your new character assigned.

![PHATPreviewSceneSettings](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/PHATPreviewSceneSettings.png)

3. Adjust any of the shapes if they don't fit well. Save it and you're finished!

# Usage

Entry and exit from ragdoll is not implemented out of the box as it depends on how you do it. Here are some examples.

## From Player Input
BP_MoveItCharacterDemo has a working input example

![RagdollBPInput](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/RagdollBPInput.png)

## From External Sources & Events

If you are making a multiplayer game then anything that can trigger ragdoll (death, hit by car) should already be replicated and you can simply call "Start Ragdoll" or "Stop Ragdoll" from the appropriate event.

_For example, a trigger volume exists in the world already, and Character Movement is replicated, so the event (hitting the trigger) that causes ragdoll is already replicated_

_If you have weapon systems in a multiplayer game, or vehicles, they are already replicated, so the event (killing a player) that causes ragdoll is already replicated_