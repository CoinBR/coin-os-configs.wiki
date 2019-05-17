# Keyboard Shortcuts

- Here are the shortcuts I would like to remember.
- Some of them are from the linux distribution itself, and some others were created by me
<sub>obs: 
<sub>- - **KP_**: means that it is a key from the numeric keypad</sub>
<sub>- - WinKey = Super

| Action | Keys | Command
|--|--|--|
| Graphically Kills a Window | Ctrl + Shift + Esc | xkill |
| Open Browser | WinKey + B | google-chrome |
| Open Terminal | WinKey + C | xfce4-terminal |
| Open File Manager | WinKey + E | thunar |
| Open File Manager as Root | Alt + WinKey + E | beesu thunar |
| Open Code Editor | WinKey + V  | gvim |
| Lock Session/Screen | WinKey + L  | xflock4 |
| Sleep | Alt + WinKey + L  | systemctl suspend |
| Hibernate | Ctrl + Alt + WinKey + L  | systemctl hibernate |
| Shutdown | Ctrl + Alt + PageDown | halt |
| Reboot | Ctrl + Alt + PageUp | reboot |
| Move Window to the Next/Right Screen | Winkey + KP_Add | move-to-next-monitor  |
| Move Window to the Previous/Left Screen | Winkey + KP_Subtract | <sub>sh -c &quot;move-to-next-monitor &amp;&amp; move-to-next-monitor&quot;</sub> 
| Change Keyboard Layout | WinKey + Space | Old: <sub>sh -c &quot;(setxkbmap -query \| grep -q &apos;layout:\s\+us&apos;) &amp;&amp; setxkbmap br \|\| setxkbmap us &quot;</sub> | 
| Go to Desktop | WinKey + D | show_desktop_key |
| Increase/Decrease Volume by 200| VolumeKey | amixer set Master 200+ |
| Increase/Decrease Volume by 50| Ctrl + VolumeKey | amixer set Master 50+ |
| Increase/Decrease Volume by 10| Alt + VolumeKey | amixer set Master 10+ |
| Increase/Decrease Volume by 5%| Shift + VolumeKey | amixer set Master 50+ |
| Go to Virtual Desktop # <sub>(# can be 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, / and *)</sub> | Alt + WinKey + # | workspace_#_key</sub> |
| Move Window to Virtual Desktop # <sub>(# can be 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, / and *)</sub> | Ctrl + WinKey + # | <sub>move_window_workspace_#_key</sub> |
| Move Window to Virtual Desktop # and Go to the same Virtual Desktop <sub>(# can be 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, / and *)</sub> | Ctrl + Alt + WinKey + # | <sub>python3 &quot;/home/coinbr/.config/shortcuts/<br>bring_current_window_and_focus_to_workspace_x.py" #</sub> |
| Tile Window Top-Left | WinKey + KP_7 | tile_up_left_key |
| Tile Window Top-Right | WinKey + KP_9   | tile_up_right_key |
| Tile Window Bottom-Left |  WinKey + KP_1 | tile_down_left_key |
| Tile Window Bottom-Right |  WinKey + KP_3 | tile_down_right_key |
| Tile Window Left |  WinKey + KP_4 | tile_left_key |
| Tile Window Right |  WinKey + KP_6 | tile_right_key |
| Tile Window Top | WinKey + KP_8  | tile_up_key |
| Tile Window Bottom | WinKey + KP_2  |  tile_down_key|
| Maximize Window | WinKey + KP_0 | maximize_window_key |
