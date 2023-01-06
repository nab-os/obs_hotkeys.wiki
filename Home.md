Here are some usage examples:

I use the [move transition](https://obsproject.com/forum/resources/move-transition.913/) plugin in obs.

After you add a transition effect it is then listed in the hotkeys.

You can check with:
`obs_hotkeys list`

## Use with [Sway](https://swaywm.org/)
Switch camera location:
```
bindsym --to-code --no-repeat Mod1+a exec "obs_hotkeys trigger Camera_left"
bindsym --to-code --no-repeat Mod1+b exec "obs_hotkeys trigger Camera_right"
```

Zoom while pressed for dramatic effects:
```
bindsym --to-code --no-repeat Mod1+c exec "obs_hotkeys trigger Zoom_on"
bindsym --to-code --release Mod1+c exec "obs_hotkeys trigger Zoom_off"
```

Use a specific controller as a streamdeck:
```
bindsym --to-code --no-repeat --input-device=<device> Mod1+d exec "obs_hotkeys trigger OBSBasic.StartStreaming"
```

To find the device identifier:
`swaymsg -t get_inputs` and look at the `Identifier` entry

To select a scene you can't trigger it with it's name because every scene has the same hotkey name.

For this you need to setup a key in the OBS Settings for each Scene selection hotkey and then trigger this key:
```
obs_hotkeys sequence OBS_KEY_F1 --shift
```