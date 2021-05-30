Various functionality is disabled in editor and only enabled in-game. This also means it wont work in sequencer. You need to go through each individual node or component and enable to appropriate setting to have them work in editor.

_Only supported by MoveIt 2.301 onwards_

# Warning

_Experimental_

I make no guarantees with Sequencer support. In theory if you enable the settings as outlined below it should work. If something doesn't work as expected then let me know via [Discord](https://discord.gg/rk3VRYv) but if changing it is a big task I may defer it and if it requires modifying base MoveIt I may simply not do it.

# Animation Graph Nodes
_Setting is named `bWorkOutsidePIE` and you can expose this on all nodes if you wish and create a single boolean to toggle all nodes for sequencer at once._

These nodes are disabled in editor by default:
* Duck
* Foot IK
* Jumping Compression
* Land Foot IK
* Landing Compression
* Landing Pose
* Look Target

# Classes
* MISkeletalMeshComponent (`bEnableTurnInPlaceOutsidePIE` - this is set on the character mesh)
* MIAnimNotifyFootstep (`bEnableOutsideGameWorld` **Note:** MoveIt does not use this notify by default. Each notify needs to be changed and you should be updating this from an external source if you choose to use them)