# This doesn't exist yet
## Feature coming in 2.4.0.0
## Draft documentation (my notes)

This behaviour is modified via console variables so that it is system-wide

By default it is disabled because this logic has a higher performance cost

# Enable it temporarily

You can type the command `mi.DisableZUp 1` (has tab completion)

# Enable it permanently

In your project go to your `Config` folder and add this to the `DefaultEngine.ini` file:

```
[SystemSettings]
mi.DisableZUp = 1
```

_If [SystemSettings] already exists just put `mi.DisableZUp = 1` under it_