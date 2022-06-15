# Set Retargeting Options
_If your character's legs are strangely wide apart you likely missed this step_

1. Open your character's skeleton and select `Options` -> `Show Retargeting Options`
1. Then change everything to `Skeleton` by right clicking the root bone and selecting `Recursively Set Translation Retargeting Skeleton`
1. Change the root and pelvis bones individually from `Skeleton` to `Animation`
1. Change all IK bones (everything under `ik_foot_root` and `ik_hand_root`) to `Animation`

[Full Image](https://raw.githubusercontent.com/DrowningDragons/MoveIt-Wiki/master/ShowRetargetOptionsV2.png)

![RetargetingOptions](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/ShowRetargetOptionsV2.png)

# == Obsolete in UE5 ==
Retarget Manager does not exist in UE5

# Retarget Manager

1. Open the `Retarget Manager`
1. Under `Set up Rig` click `Select Rig` dropdown and choose `SRIG_MoveIt`.
1. If your bone name and structure perfectly matches UE4 mannequin, you are probably already done. Go through every bone here and choose the corresponding bones on your skeleton.

[Full Image](https://raw.githubusercontent.com/DrowningDragons/MoveIt-Wiki/master/RetargetManagerV2.png)

![OpenRetargetManager](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/RetargetManagerV2.png)

[Full Image](https://raw.githubusercontent.com/DrowningDragons/MoveIt-Wiki/master/SelectRigV2.png)

![OpenRetargetManager](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/SelectRigV2.png)
