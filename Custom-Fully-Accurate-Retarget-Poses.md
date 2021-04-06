These are mathematically generated using 3D animation software. **This takes some time, so it isn't free.**

If you want one (or more) then jump in the Discord and DM me with a picture showing your character's skeleton(s).

You will need to send me the character's skeleton as an FBX and you will get back an FBX containing an animation file that can then be used as a retarget pose.

## How to use the animation file as a retarget pose

### Step One: Import the animation FBX file

Make sure you import animations, and that the correct skeleton is selected.

### Step Two: Create a Pose Asset from the animation

1. Right click on the animation
1. Extend `Create`
1. Select `Create PoseAsset`

[Full Image](https://raw.githubusercontent.com/DrowningDragons/MoveIt-Wiki/master/MathematicalRetargetPose_V2_CreateContext.png)

![AddMovementInput](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/MathematicalRetargetPose_V2_CreateContext.png)

### Step Three: Accept

1. It is recommended to type the name of the pose, eg. `BindPose` into the box labeled "[OPTIONAL] Pose Names (one name for each line)
1. Hit Accept
1. Name the resulting asset

### Step Four: Change Retarget Pose

1. Open Character's Skeleton
1. Open Retarget Manager
1. Click `Modify Pose`
1. In the dropdown box select the new pose asset
1. Ensure the pose name is the one you typed in [Step Three](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Custom-Fully-Accurate-Retarget-Poses#step-three-accept)
1. Click Import
1. Ensure the pose is updated and changes when toggling between `View Pose` and `Hide Pose`

### Finished

You should now have perfect retargeting results.