This is a short tutorial to get started with MoveIt!

1. Add MoveIt to your project and enable the plugin
2. In Content Browser "View Options" make sure "Show Plugin Content" is enabled
![ViewOptionsPluginContent](https://github.com/DrowningDragons/MoveIt-Wiki/blob/master/ViewOptionsContentPlugin.png)
3. Create or reparent a character inheriting from AMICharacter (NOT the BP_MoveItCharacterDemo)
4. Retarget AB_MoveItMannequin to your own character. Retargetting documentation and guides are [available from Epic here](https://docs.unrealengine.com/en-US/Engine/Animation/AnimationRetargeting/index.html) and a MoveIt! specific tutorial is coming soon

5. Assign your mesh and newly retargeted animation instance to the character
6. Optionally replace animations with your own. MoveIt! animations were hand animated in a short period of time with the intention of being replaced.
7. Optionally remove the strafe node if you intend to use a blendspace from a motion capture package (or otherwise).