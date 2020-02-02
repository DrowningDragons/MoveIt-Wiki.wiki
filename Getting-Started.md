This is a basic tutorial to get started with MoveIt! It requires everything you need to know to integrate the system with your custom character.

# Video Tutorial
This tutorial is available in Video Format:
 * [Getting Started Tutorial Part 1](https://youtu.be/87JhdkSbgOI)
 * [Getting Started Tutorial Part 2: Replacing Animations](https://youtu.be/nVHlVBEo7Z0)

# Enabling the plugin
1. Add MoveIt to either the engine or your project and make sure the plugin is enabled

2. In Content Browser "View Options" make sure "Show Plugin Content" is enabled

_Note: If it is an engine plugin any modifications you make wont be restricted to this project, if you want to modify default assets then it might be best to copy them to your project_

[Full Image](https://raw.githubusercontent.com/DrowningDragons/MoveIt-Wiki/master/ViewOptionsContentPlugin.png)

![ViewOptionsPluginContent](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/ViewOptionsContentPlugin.png)

# Creating the character
3. Create or reparent a character inheriting from AMICharacter. If reparenting, you should save a backup first.

_Do not inherit from BP_MoveItCharacterDemo, but you can duplicate it and use it if you want to see your character working with demo features._

# Adding the bones and sockets
_Look at SKL_Mannequin in the MoveIt content folder for a clear example of what is expected_

4. Add the following bones and sockets (stick to the names, it will save you a ton of trouble later when setting up anim graph) to your character's skeleton
    * Virtual bone thigh_l to calf_l named "VB thigh_l_calf_l"
    * Virtual bone thigh_r to calf_r named "VB thigh_r_calf_r"
    * Virtual bone upperarm_l to lowerarm_l named "VB upperarm_l_lowerarm_l"
    * Virtual bone upperarm_r to lowerarm_r named "VB upperarm_r_lowerarm_r"
    * Socket to head named "eye_level" (place it where the eyes of your character are roughly)
    * Socket to foot_l named "footstep_l" (place it where you want footstep particles to spawn from)
    * Socket to foot_r named "footstep_r" (place it where you want footstep particles to spawn from)

5. Your skeleton MUST have the IK setup found on default Mannequin:
    * ik_foot_root
        * ik_foot_l
        * ik_foot_r
    * ik_hand_root
        * ik_hand_gun
            * ik_hand_l
            * ik_hand_r

# Retarget
6. Retarget AB_MoveItMannequin to your own character. [Check the retargeting guide available here](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Animation-Retargeting)

_Epic's Retargetting documentation and guides are available from Epic [here (basic)](https://docs.unrealengine.com/en-US/Engine/Animation/AnimationRetargeting/index.html) and [here (retargeting manager)](https://docs.unrealengine.com/en-US/Engine/Animation/Persona/BasePoseManager/index.html)_

7. This step is only required if your bone names are not identical to UE4 mannequin: Go through every node in the animation graph and assign the correct corresponding bone. _Note: They're NOT case sensitive_

8. Assign your mesh and newly retargeted animation instance to the character created in step 3

# Transfer Physics Asset
Did you know you can transfer physics assets? This is a required step or the character mesh WILL detach when any impact physics or ragdoll is applied. Alternatively, if you want to keep your own physics asset, make sure the root bone has a kinematic shape that the pelvis is constrained to.

9. To get started go to "MoveIt Contents" and duplicate /Character/Mesh/PHAT_Mannequin - Name it whatever you like

10. Open it up. Under "Preview Scene Settings" select your character. The Physics Asset will reopen with your new character assigned.

[Full Image](https://raw.githubusercontent.com/DrowningDragons/MoveIt-Wiki/master/PHATPreviewSceneSettings.png)

![PHATPreviewSceneSettings](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/PHATPreviewSceneSettings.png)

11. Adjust any of the shapes if they don't fit well. Save it.

12. Assign the physics asset to your mesh.

# Replace Animations
13. Retarget the get up ragdoll animations and assign them to your character (they wont be retargetted or reassigned with the rest)

14. Optionally replace animations with your own. MoveIt! animations were hand animated in a short period of time with the intention of being replaced.

15. Optionally remove the strafe node if you intend to use a blendspace from a motion capture package (or otherwise). Tutorial coming soon.

16. Make sure to apply the information found in [Required Knowledge](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Required-Knowledge)