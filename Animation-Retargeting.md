There are some conveniences in place that you get with MoveIt! when retargeting.

In this guide I will retarget TwinBlast from Paragon. This is his ShadowOps skin.

You should have already started or completed [Getting Started](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Getting-Started)

# Set Retargeting Options
Open your character's skeleton and select Options->Show Retargeting Options

![RetargetingOptions](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/RetargetingOptions.png)

1. Change everything to "Skeleton" by right clicking the root bone and selecting "Recursively Set Translation Retargeting Skeleton"

![RetargetSkeleton](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/RetargetSkeleton.png)

2. Change the root and pelvis bones individually from "Skeleton" to "Animation"

3. Change all IK bones (everything under ik_foot_root and ik_hand_root) to "Animation"

# Retarget Manager

4. Open the retarget manager

![OpenRetargetManager](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/OpenRetargetManager.png)

Under "Set up Rig" click "Select Rig" dropdown and choose "SRIG_MoveIt_Mannequin".

If your bone name and structure perfectly matches UE4 mannequin, you are probably already done. Go through every bone here and choose the corresponding bones on your skeleton.

# Retargeting

5. Make a new folder before proceeding, a lot of new assets will be made

6. Go to "MoveIt Content" folder and right click on "AB_MoveItMannequin" then choose "Retarget Anim Blueprints" -> "Duplicate Anim Blueprints and Retarget". Select your skeleton

_They should both be in matching T-Poses. If your skeleton is in an A-Pose (arms closer to side) then you can put the Mannequin into an A-Pose by opening his skeleton. Open the retarget manager. Get him into A-Pose by selecting "Modify Pose" in the bottom-right of the left-most panel. Select "MoveIt_Mannequin_APose" then click "Import"_

If you're still stuck on getting an accurate pose, [check the epic documentation here](https://docs.unrealengine.com/en-US/Engine/Animation/Persona/BasePoseManager/index.html)

7. Choose whether to use "Allow remapping to existing assets" or not which will completely replace existing files. You should backup immediately before this step if you are planning to do this. Retargeting often goes wrong! This process is strongly recommended _against_, it is quite tedious and painful by comparison

8. Select "Change..." to specify a folder to retarget to. If you fail to do this, it will go in the root content folder (lots of files) then hit the "Retarget" button.

9. You will see you now have a lot of files. Organize them as you see fit (or don't). Check the animations. If they look strange or warped then [check the epic documentation here](https://docs.unrealengine.com/en-US/Engine/Animation/Persona/BasePoseManager/index.html) or [jump into the Discord for support](https://discord.gg/rk3VRYv)

10. The retargeting is now complete and you should proceed with the [Basic Usage](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Basic-Usage) guide.