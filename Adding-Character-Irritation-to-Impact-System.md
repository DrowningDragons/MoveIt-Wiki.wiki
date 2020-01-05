Characters play both grunting and voice effects when hit.

Currently the voice effects implementation is very minimal as everyone's desired implementation can differ.

What happens currently, is the first time you bump a character it plays a voice -> grunt on repeated bumps until timer -> play a voice. Which isn't very desirable.

This tutorial will talk about adding an irritation system so they have to become irritated before playing a voice line. It may will also involve a global timer so that different NPCs don't overlap voice lines or play them too frequently.

COMING SOON