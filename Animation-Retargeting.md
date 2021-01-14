Page incomplete.

NOTE TO SELF: use custom tool to sort anims

# Set Retargeting Options
_If your character's legs are strangely wide apart you likely missed this step_

1. Open your character's skeleton and select `Options` -> `Show Retargeting Options`
1. Then change everything to `Skeleton` by right clicking the root bone and selecting `Recursively Set Translation Retargeting Skeleton`
1. Change the root and pelvis bones individually from `Skeleton` to `Animation`
1. Change all IK bones (everything under ik_foot_root and ik_hand_root) to `Animation`

[Full Image](https://raw.githubusercontent.com/DrowningDragons/MoveIt-Wiki/master/ShowRetargetOptionsV2.png)

![RetargetingOptions](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/ShowRetargetOptionsV2.png)

[Full Image](https://raw.githubusercontent.com/DrowningDragons/MoveIt-Wiki/master/RetargetSkeleton.png)

![RetargetSkeleton](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/RetargetSkeleton.png)

# Retarget Manager

1. Open the `Retarget Manager`
1. Under `Set up Rig` click `Select Rig` dropdown and choose `SRIG_MoveIt_Mannequin`.
1. If your bone name and structure perfectly matches UE4 mannequin, you are probably already done. Go through every bone here and choose the corresponding bones on your skeleton.

[Full Image](https://raw.githubusercontent.com/DrowningDragons/MoveIt-Wiki/master/OpenRetargetManager.png)

![OpenRetargetManager](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/OpenRetargetManager.png)

# Retargeting

5. Make a new folder before proceeding, a lot of new assets will be made

6. Go to "MoveIt Content" folder and right click on "AB_MoveItMannequin" then choose "Retarget Anim Blueprints" -> "Duplicate Anim Blueprints and Retarget". Select your skeleton

_If your skeleton is in an A-Pose (arms closer to side) then you can put the Mannequin into an A-Pose by opening his skeleton, open the retarget manager, select "Modify Pose" in the bottom-right of the left-most panel. Press "Reset"_

If you're still stuck on getting an accurate pose, [check the epic documentation here](https://docs.unrealengine.com/en-US/Engine/Animation/Persona/BasePoseManager/index.html)

7. Select "Change..." to specify a folder to retarget to. If you fail to do this, it will go in the root content folder (lots of files) then hit the "Retarget" button.

8. You will see you now have a lot of files. Organize them as you see fit (or don't). Check the animations. If they look strange or warped then [check the epic documentation here](https://docs.unrealengine.com/en-US/Engine/Animation/Persona/BasePoseManager/index.html) or [jump into the Discord for support](https://discord.gg/rk3VRYv)

9. The retargeting is now complete and you should proceed with the [Getting Started](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Getting-Started) guide.