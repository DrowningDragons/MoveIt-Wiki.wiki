# Footsteps & Surface Impacts
Footsteps use a physically accurate detection system to see when something collides with a foot. This is also extended to any other bone, such as the hands and head during ragdoll.

There is an optional anim notify you can use instead if you want to use the traditional method.

This notify is used with turn in place animations as they do not correctly trigger the footsteps. Custom motion capture packs or custom animations that physically lift the foot off the ground probably wont require this notify.

This system is referred to as a 'surface impact' as it goes well beyond simple footsteps.

Different sounds and particle effects can be played at different volumes and pitches based on physical materials.

## Physical Material Setup
There is a default physical material on MICharacter that will trigger anytime a surface doesn't have a physical material assigned which can be useful for not needing to assign to every single material.

_You can find an example physical material that MoveIt! uses as a default in "MoveIt Content" -> "Impacts" called "PM_MIDefault"_

_Once you've assigned it and run around in the game, you will notice you now have footstep sounds and particles. Try it out by making a cube, setting mobility to movable, then pressing F8 (eject) during play in editor and moving the cube into his feet. Notice how even though he doesn't move the footsteps can still trigger_

_When you go into ragdoll, the hands and head now play the same effects when colliding_

## Physical Material Assignment

You can create materials for each surface type and assigning them to your actual materials. Read the tooltips, they are very thorough and informative.

# Hitting and Scuffing Walls
Hitting a wall is when you run directly into it. Scuffing a wall is when you run alongside it (rubbing your shoulder/limbs on the wall).

Hitting and scuffing both have an associated particle and sound. Hitting also causes physical animation to make your character recoil.

All of the settings for this are well documented through their tooltips and can be found in your character blueprint. _Filter Character Details Panel with "Impact" to see them_

# Hitting characters
Characters can cause physical recoil when walking into each other, as well as grunting in response. There is also an option to play voices at a set interval.

Voices require additional setup for a believable result, and its up to you how you want to implement this. Irritation system? X amount of grunts nets a voice response? Override "Can Play Hit By Character Voice" to get started

# Disabling physical animation
Simply set the bone name to "None".

# Impact: Shot
This is a neat little system that allows physical animation to be played per-bone as a hit reaction, essentially allowing bone twitching when getting shot. Leave the Bone Name empty (its left over from other impact systems).

## Shot Impact Bone Redirects
Some bones just don't look good getting shot, like the hands or feet. And especially the pelvis! If you twitch the pelvis the entire skeleton is going to twitch and it will look strange. Here you can map bones you don't want playing physical animation to corresponding bones that you DO want playing physical animation.

All of the issue bones (mentioned above) are setup for you already.

## How to make the bone actually twitch
Simply call `MICharacter -> Take Shot Physics Impact` and feed it the requested information. Tell it which bone was hit, what mesh was hit, the hit normal (all of this stuff is available from a line trace!) as well as how much impulse to apply for Hit Magnitude.