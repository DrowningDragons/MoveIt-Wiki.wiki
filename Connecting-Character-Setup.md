# Assign Ragdoll to Mesh
1. Open your Character's Mesh
1. Under `Asset Details` scroll down to the category `Physics`
1. Change `Physics Asset` to the new Physics Asset you created in the [Transfer Physics Asset](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Transfer-Physics-Asset) tutorial

[Full Image](https://raw.githubusercontent.com/DrowningDragons/MoveIt-Wiki/master/PHATWraithAssignedMeshV2.png)

![PHATWraithAssignedV2](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/PHATWraithAssignedMeshV2.png)

# Assign Mesh to Character
1. Open the character you made in [Character Setup](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Character-Setup#duplicate-base-character)
1. Select the mesh
1. Assign your mesh

[Full Image](https://raw.githubusercontent.com/DrowningDragons/MoveIt-Wiki/master/AssignMeshToCharacterV2.png)

![AssignMeshToCharacterV2](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/AssignMeshToCharacterV2.png)

# Assign Animation Blueprint to Mesh
1. With the character mesh still selected, change `Anim Class` to the `Animation Blueprint` you retargeted in [Animation Retargeting](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Animation-Retargeting)

[Full Image](https://raw.githubusercontent.com/DrowningDragons/MoveIt-Wiki/master/AssignABV2.png)

![AssignABV2](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/AssignABV2.png)

# Assign Ragdoll Animations
1. Still in your character, select the character itself
1. Scroll down to the `Ragdoll` category and change `Ragdoll Stand Up Face` and `Ragdoll Stand Up Back` to the mesh-specific animations (by default MoveIt's will still be assigned and will cause serious glitches if you try to stand back up from Ragdoll using them)

[Full Image](https://raw.githubusercontent.com/DrowningDragons/MoveIt-Wiki/master/SelectCharacterItselfV2.png)

![SelectCharacterItselfV2](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/SelectCharacterItselfV2.png)

[Full Image](https://raw.githubusercontent.com/DrowningDragons/MoveIt-Wiki/master/AssignRagdollAnimsV2.png)

![AssignRagdollAnimsV](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/AssignRagdollAnimsV2.png)

# Set Default Movement Mode
1. If you scroll to the top you will notice 3 options `Orient to View`, `Orient to Movement`, and `Orient To Movement with Cycle`
1. These have the same effect as `Set Movement System` except its performed in the editor so there is no need for you to set it at runtime
1. If you are unfamiliar with these settings the best thing to do is try them in turn and see how your character handles differently
1. Use these options to set the default behaviour

[Full Image](https://raw.githubusercontent.com/DrowningDragons/MoveIt-Wiki/master/MoveSettingsV2.png)

![MoveSettingsV2](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/MoveSettingsV2.png)