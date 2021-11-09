# This doesn't exist yet
## Feature coming in 2.4.0.0
## Draft documentation (my notes)

This behaviour is modified via console variables so that it is system-wide

By default Z-Up behaviour is enabled because this logic has a higher computation cost

The console variable uses 0 for disabled and 1 for enabled

# Enable it temporarily

_This is only for testing purposes_

You can type the command `mi.EnableZUp 0` (has tab completion) _before playing the game_

# Enable it permanently

_For non-testing purposes, you should do this_

In your project go to your `Config` folder and add this to the `DefaultEngine.ini` file:

```
[SystemSettings]
mi.EnableZUp = 0
```

_If [SystemSettings] already exists just put `mi.EnableZUp = 0` under it_

# Changing during runtime

You cannot - this is cached for performance reasons