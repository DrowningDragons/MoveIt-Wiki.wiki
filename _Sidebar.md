# Navigation
***

[Support Discord Server](https://discord.gg/rk3VRYv)

[Default MoveIt Input File](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Default-MoveIt-Input-File)  [[ D 
 ]](https://raw.githubusercontent.com/DrowningDragons/MoveIt-Wiki/master/DefaultInput.ini)

***

* [Home](https://github.com/DrowningDragons/MoveIt-Wiki/wiki)
* [Change Log](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Change-Log)
* [Community Requests](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Community-Requests)
## Core Knowledge & Usage
_Prerequisite knowledge for using MoveIt_

[[ Video Playlist ]](https://youtube.com/playlist?list=PLGViK3O2D2jodtL1Ilq070bCpDBrffnRo)

 * [Project Setup](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Project-Setup) [[ V ]](https://youtu.be/xuFySVjifAg)
 * [Character Requirements](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Character-Requirements)  [[ V ]](https://youtu.be/_Ui4rispPMU)
 * [Character Setup](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Character-Setup)  [[ V ]](https://youtu.be/NKR4Aomt5y8)
   * Optional: [Adding Missing IK Bones](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Adding-Missing-IK-Bones) 
 [[ V ]](https://youtu.be/RgDa2feT-QE)
 * [Retargeting Preparation](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Retargeting-Preparation)  [[ V ]](https://youtu.be/03mHlqEteJM)
 * [Animation Retargeting](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Animation-Retargeting)  [[ V ]](https://youtu.be/DXEWMsMsn2c)
   * Optional: [MetaHuman](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/MetaHuman)
   * Optional: Non-UE4 Character
   * Optional: Custom Retarget Pose
   * Optional: [Custom Fully Accurate Retarget Poses](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Custom-Fully-Accurate-Retarget-Poses)
 * [Foot IK Setup](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Foot-IK-Setup)  [[ V ]](https://youtu.be/_3aT-8by2pE)
 * [Transfer Physics Asset](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Transfer-Physics-Asset)  [[ V ]](https://youtu.be/OO9v4tH52ZE)
 * [Connecting Character Up](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Connecting-Character-Up)  [[ V ]](https://youtu.be/aEJBWJ1hZT8)
 * [View Component](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/View-Component)  [[ V ]](https://youtu.be/o1Juikr2V-c)
 * [Spring Arm](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Spring-Arm)  [[ V ]](https://youtu.be/lH8iBnAPzxY)
 * [Weapon Poses & Aim Offsets](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Weapon-Poses-&-Aim-Offsets)
 * [Collisions & Physical Materials](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Collisions-&-Physical-Materials)  [[ V ]](https://youtu.be/Qp2az5UjpWQ)
## Movement
_Settings, Look & Feel_
 * Pivoting
 * Turn In Place
   * Animation Creation & Setup
 * Matching Animation to Movement (Start / Stop)
 * Turning Circle
 * Cycled Movement
 * Coyote Time & Bunny Time
 * Strafing
 * Walking
 * Foot IK
 * Animation Instance Settings
 * Animation State Machine Overview
## Features
_Expanding your MoveIt knowledge_
 * Custom Physics Assets
 * Switching to ALS Animations
 * Performance (LOD & FX)
 * Root Motion Montage & Turn In Place
 * Floor Sliding
 * Crouch Running
 * Orient To Floor
 * LookAt Node
 * Duck Node
 * ViewComponent for Non-MoveIt Characters
 * [Sequencer](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Sequencer)
## Game Types
_Common game types with MoveIt_
 * ShooterGame
 * [Twin Stick](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Twin-Stick)
 * Point & Click
 * [Mario Odyssey & Zelda BOTW](https://youtu.be/pcu4ikU3wu8)
## Building a Game with MoveIt!
**Game Name: Courier** (Working Title)

_Here we build a full playable multiplayer game with GAS for prediction and MoveIt for locomotion_
* Introduction (This is only available upon completion of entire series, it shows what you will make) - note to self, this will be done in C++, tell users that + intermediate level, need to be familiar with VS
* Project Setup
  * Download some free content
  * Setup the free content
  * Setup character for MoveIt
    * [Optional] Adding missing IK bones
* Base Systems
  * Creating Base Classes
  * Basic Character Serialization
  * Basic Character Customization
  * Spawning character into level and loading customizations
  * Replication for customizations
  * Setting up a proper testing environment for multiplayer systems
* Character Setup
  * Player Controller & Camera Manager
  * Unarmed Movement
  * Unarmed Camera
  * Adding cosmetics to movement
  * Using Replica for voice acting
* GAS Core (Gameplay Abilities System)
  * Setting up GAS initially
  * Creating attributes
    * UI Setup
  * Equipment
  * Weapon Switching
* Using Paragon Assets for Armed Animations
* GAS Weapons
  * Attacking
    * Creating basic melee attack
    * Framerate independent melee
    * Creating attack delays
    * Creating attack combos
    * Taking damage
    * Stun effect
    * Cosmetics
* GAS Movement Abilities
  * Dodging
* GAS Inventory
  * Inventory
    * Gathering
    * Crafting
    * Monster Hunter Cooking
  * [Possible] Building System (Like SGK)
* AI setup
  * Annoyance system for AI
    * Reaction
    * Retaliation
  * Look Where You're Going
  * AI Behaviours
  * AI Attack Player
## Game Features
_Common game features with MoveIt_
 * Survival
   * GAS Integration
   * Inventory
   * Equipment
   * Gathering
   * Crafting
   * Building System
   * Monster Hunter Cooking System
 * Melee System
   * Frame-rate independent hit detection
   * Input processing
   * GAS Integration
 * Stamina for Sprinting
 * Annoyance AI
 * Jetpack Movement
## Community User Tutorials
_Tutorials contributed by community members_
 * [Integration with ArcInventory by RoyAwesome](https://punyhumangames.github.io/ArcPluginsDocumentation/arcinventory/integrations/moveit/)
## Troubleshooting
 * [Known Issues & Bugs](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Known-Issues-&-Bugs)

***

***

# Legacy Documentation
#### V1

***

### Basic Setup
 * [Project Setup](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Project-Setup-V1)
 * [Required Knowledge](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Required-Knowledge)
 * [Getting Started](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Getting-Started)
 * [View Component Setup](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/View-Component-V1)
 * [Animation Retargeting](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Animation-Retargeting-V1)
 * [AI Settings](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/AI-Settings)
### Guides & Tutorials
 * [Character Movement Properties](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Character-Movement-Properties)
 * [Turn In Place](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Turn-In-Place-Setup)
 * [Strafing](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Strafing)
 * [Ragdoll](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Ragdoll)
 * [Impact Systems & Footsteps](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Impact-Systems-&-Footsteps)
 * [Weapons](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Weapons)
 * [Orient to Ground](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Orient-to-Ground)
 * [Look Targets](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Look-Targets)
 * [Add Stamina to Sprinting](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Add-Stamina-to-Sprinting)
 * [Cycled Movement & Pivoting (Mario & Zelda Movement)](https://github.com/DrowningDragons/MoveIt-Wiki/wiki/Cycled-Movement-&-Pivoting-(Mario-&-Zelda-Movement))
***
