# Per-weapon modification
In your weapon BP or class, add the MIWeapon struct and set the defaults as desired.

_The "animation stance" will determine what aim offsets and animation selections are used in the anim graph, open it up to see what its doing - You will likely want to extend this!_

In the character blueprint (or C++), override "Get Weapon Anim Info", get your current equipped weapon, and return it's MIWeapon struct.

Now when you play the game, provided the Get Weapon Anim Info struct and the anim graph are correctly setup, you will be able to adjust the weapon's position relative to the character by modifying "Weapon Offset" on each weapon.

# Off-Hand Placement
The off-hand is placed using a socket on the weapon's skeleton and can be adjusted in real-time.

_For ease of use name this socket "offhand_grip" or at least use a consistent name then change the default in MIWeapon of your base weapon blueprint._

To adjust the offhand's position, play the game, equip the weapon, then open it's skeletal mesh and move the socket, watch the hand move in real time in your game. Save the skeleton when you're done.

# Animation Graph React to Aiming
If you want the IsAiming properties to work in the animation graph, you need to override "Is Aiming Weapon" in the character BP/class.