Page incomplete.

NOTE TO SELF: use custom tool to sort anims

# Retargeting

1. Make a new folder before proceeding, a lot of new assets will be made
1. Go to `MoveIt Content` folder and right click on `AB_MoveIt` then choose `Retarget Anim Blueprints` -> `Duplicate Anim Blueprints and Retarget`.
1. Select your skeleton

# Correcting the Pose

If your skeleton is in the same pose as the MoveIt character you can skip this.

## Switch MoveIt to T-Pose
MoveIt is in a T-Pose by default, however if you have changed the pose then you can use these steps to reset to T-Pose.

1. Open `SKL_MoveIt` and open `Retarget Manager`
1. At the bottom-left of the screen press `Modify Pose`
1. Click the drop-down and select `MoveIt_Mannequin_TPose`
1. Press `Import`

## Switch MoveIt to A-Pose
Many characters, especially from Paragon use an A-Pose by default. Use these steps to get the MoveIt mannequin into an A-Pose.

1. Open `SKL_MoveIt` and open `Retarget Manager`
1. At the bottom-left of the screen press `Modify Pose`
1. Press `Reset`

## Switch to custom Pose

If your character is inherently different it will require a unique pose to closely match the animations. This will later be covered by a tutorial that doesn't exist yet.

If you're still stuck on getting an accurate pose, [check the epic documentation here](https://docs.unrealengine.com/en-US/Engine/Animation/Persona/BasePoseManager/index.html)

# Retarget

1. Go to `MoveIt Content` folder and right click on `AB_MoveIt` then choose `Retarget Anim Blueprints` -> `Duplicate Anim Blueprints and Retarget`
1. Select your skeleton which should now be in the correct pose
1. Select `Change...` to specify a folder to retarget to. If you fail to do this, it will go in the root content folder (LOTS of files)
1. Set any options for renaming the animation files if you wish
1. Click the `Retarget` button

8. You will see you now have a lot of files. Organize them as you see fit (or don't). Check the animations. If they look strange or warped then [check the epic documentation here](https://docs.unrealengine.com/en-US/Engine/Animation/Persona/BasePoseManager/index.html) or [jump into the Discord for support](https://discord.gg/rk3VRYv)

9. The retargeting is now complete and you should proceed with the [Getting Started](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Getting-Started) guide.