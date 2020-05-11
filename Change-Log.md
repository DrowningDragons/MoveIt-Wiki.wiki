## 1.11 (Coming Soon)
* Start & stop animations
* Corrected editor module type (caused issues with standalone animations)
* Changed the default ground friction, makes the movement much nicer
* Changed the cameras to have nicer angles
* Turn in place tool: Removed need for specified angle with distance based curve and fixed issue when processing multiple assets
* Fixed bug with incline curves in CMC returning incorrect value
* Removed CanEditChange in favour of EditCondition (thanks to obsoletion of 4.22) - this also fixes the warnings in 4.25 due to UProperty change to FProperty

## 1.10 (Coming Soon)
* New turn in place system (based on Fortnite's)
  * Animation tools (for extracting curves from root motion and modifying existing curves to be compatible)
* New animations for both unarmed and rifle states
* Bug fix: Foot IK node would shift pelvis weight back or forward (depending on pose) while Idle
* Fixed Anim Graph ordering (better aim offset and weapon pose posing)

## 1.03
* Removed unnecessary check that could cause issues

## 1.02
* Fixed missing null check for anim node TranslatePoleVectors

## 1.01

* Fixed issue with GetMaxBrakingDeceleration sprint detection