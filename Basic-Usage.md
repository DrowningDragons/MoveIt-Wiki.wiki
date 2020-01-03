This is a short tutorial to get started with MoveIt!

1. Add MoveIt to your project and enable the plugin
2. In Content Browser "View Options" make sure "Show Plugin Content" is enabled
![ViewOptionsPluginContent](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/ViewOptionsContentPlugin.png)
3. Create or reparent a character inheriting from AMICharacter (NOT the BP_MoveItCharacterDemo)
4. Add virtual bones from thigh_l -> calf_l and upperarm_l -> lowerarm_l (and same for the right side) - the names should be "VB thigh_l_calf_l" and "VB upperarm_l_lowerarm_l" respectively. Using these names will reduce headache later.
5. If your skeleton does not have the IK setup found on mannequin (ik_foot_root, ik_hand_root, ik_foot_l, etc...) it MUST be added
6. Retarget AB_MoveItMannequin to your own character. Retargetting documentation and guides are [available from Epic here](https://docs.unrealengine.com/en-US/Engine/Animation/AnimationRetargeting/index.html) and a MoveIt! specific tutorial is coming soon
7. This step is only required if your bone names are not identical to UE4 mannequin: Go through every node in the animation instance and assign the correct corresponding bone
8. Assign your mesh and newly retargeted animation instance to the character 
9. Optionally replace animations with your own. MoveIt! animations were hand animated in a short period of time with the intention of being replaced.
10. Optionally remove the strafe node if you intend to use a blendspace from a motion capture package (or otherwise).