# Keyboard Shortcuts


[Full configured XFCE4 file](https://github.com/CoinBR/coin-os-configs/blob/master/home/coinbr/.config/xfce4/xfconf/xfce-perchannel-xml/xfce4-keyboard-shortcuts.xml) 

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
| Maximize Window | WinKey + KP_5 | maximize_window_key |

***

If using XFCE, you can add these properties to the file ***~/.config/xfce4/xfconf/xfce-perchannel-xml/xfce4-keyboard-shortcuts.xml***

`
      <property name="&lt;Control&gt;&lt;Alt&gt;Escape" type="string" value="xkill"/>
      <property name="&lt;Super&gt;b" type="string" value="google-chrome"/>
      <property name="&lt;Super&gt;c" type="string" value="xfce4-terminal"/>
      <property name="&lt;Super&gt;e" type="string" value="thunar"/>
      <property name="&lt;Super&gt;l" type="string" value="xflock4"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;l" type="string" value="systemctl suspend"/>
      <property name="&lt;Primary&gt;&lt;Alt&gt;&lt;Super&gt;l" type="string" value="systemctl hibernate"/>
      <property name="&lt;Super&gt;KP_Add" type="string" value="move-to-next-monitor"/>
      <property name="&lt;Super&gt;KP_Subtract" type="string" value="sh -c &quot;move-to-next-monitor &amp;&amp; move-to-next-monitor&quot;"/>
      <property name="&lt;Super&gt;v" type="string" value="sh -c &quot;cd /home/coinbr/programming &amp;&amp; gvim &amp;&quot;"/>
      <property name="&lt;Primary&gt;&lt;Alt&gt;Page_Down" type="string" value="halt"/>
      <property name="&lt;Primary&gt;&lt;Shift&gt;&lt;Alt&gt;Page_Up" type="string" value="sh -c &quot;reboot&quot;"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;e" type="string" value="beesu thunar"/>
      <property name="&lt;Super&gt;space" type="string" value="sh -c &quot;(setxkbmap -query | grep -q &apos;layout:\s\+us&apos;) &amp;&amp; setxkbmap br || setxkbmap us &quot;"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;e" type="string" value="beesu thunar"/>
      <property name="Print" type="string" value="shutter"/>
      <property name="&lt;Primary&gt;&lt;Alt&gt;Delete" type="string" value="xfce4-taskmanager"/>
      
      <property name="&lt;Primary&gt;XF86AudioRaiseVolume" type="string" value="amixer set Master 50+"/>
      <property name="&lt;Primary&gt;XF86AudioLowerVolume" type="string" value="amixer set Master 50-"/>
      <property name="&lt;Alt&gt;XF86AudioLowerVolume" type="string" value="amixer set Master 10-"/>
      <property name="&lt;Alt&gt;XF86AudioRaiseVolume" type="string" value="amixer set Master 10+"/>
      <property name="&lt;Shift&gt;XF86AudioLowerVolume" type="string" value="amixer set Master 5%-"/>
      <property name="&lt;Shift&gt;XF86AudioRaiseVolume" type="string" value="amixer set Master 5%+"/>

      <property name="&lt;Super&gt;d" type="string" value="show_desktop_key"/>
      <property name="&lt;Super&gt;KP_0" type="string" value="maximize_window_key"/>

      <property name="&lt;Super&gt;KP_7" type="string" value="tile_up_left_key"/>
      <property name="&lt;Super&gt;KP_9" type="string" value="tile_up_right_key"/>
      <property name="&lt;Super&gt;KP_1" type="string" value="tile_down_left_key"/>
      <property name="&lt;Super&gt;KP_3" type="string" value="tile_down_right_key"/>
      <property name="&lt;Super&gt;KP_4" type="string" value="tile_left_key"/>
      <property name="&lt;Super&gt;KP_6" type="string" value="tile_right_key"/>
      <property name="&lt;Super&gt;KP_8" type="string" value="tile_up_key"/>
      <property name="&lt;Super&gt;KP_2" type="string" value="tile_down_key"/>
      
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_Divide" type="string" value="workspace_2_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_Multiply" type="string" value="workspace_3_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_7" type="string" value="workspace_4_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_8" type="string" value="workspace_5_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_9" type="string" value="workspace_6_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_4" type="string" value="workspace_7_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_5" type="string" value="workspace_8_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_6" type="string" value="workspace_9_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_1" type="string" value="workspace_10_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_2" type="string" value="workspace_11_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_3" type="string" value="workspace_12_key"/>

      <property name="&lt;Alt&gt;&lt;Super&gt;KP_Divide" type="string" value="workspace_2_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_Multiply" type="string" value="workspace_3_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_7" type="string" value="workspace_4_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_8" type="string" value="workspace_5_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_9" type="string" value="workspace_6_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_4" type="string" value="workspace_7_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_5" type="string" value="workspace_8_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_6" type="string" value="workspace_9_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_1" type="string" value="workspace_10_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_2" type="string" value="workspace_11_key"/>
      <property name="&lt;Alt&gt;&lt;Super&gt;KP_3" type="string" value="workspace_12_key"/>

      <property name="&lt;Primary&gt;&lt;Super&gt;KP_Divide" type="string" value="move_window_workspace_2_key"/>
      <property name="&lt;Primary&gt;&lt;Super&gt;KP_Multiply" type="string" value="move_window_workspace_3_key"/>
      <property name="&lt;Primary&gt;&lt;Super&gt;KP_7" type="string" value="move_window_workspace_4_key"/>
      <property name="&lt;Primary&gt;&lt;Super&gt;KP_8" type="string" value="move_window_workspace_5_key"/>
      <property name="&lt;Primary&gt;&lt;Super&gt;KP_9" type="string" value="move_window_workspace_6_key"/>
      <property name="&lt;Primary&gt;&lt;Super&gt;KP_4" type="string" value="move_window_workspace_7_key"/>
      <property name="&lt;Primary&gt;&lt;Super&gt;KP_5" type="string" value="move_window_workspace_8_key"/>
      <property name="&lt;Primary&gt;&lt;Super&gt;KP_6" type="string" value="move_window_workspace_9_key"/>
      <property name="&lt;Primary&gt;&lt;Super&gt;KP_1" type="string" value="move_window_workspace_10_key"/>
      <property name="&lt;Primary&gt;&lt;Super&gt;KP_2" type="string" value="move_window_workspace_11_key"/>
      <property name="&lt;Primary&gt;&lt;Super&gt;KP_3" type="string" value="move_window_workspace_12_key"/>

      <property name="&lt;Primary&gt;&lt;Alt&gt;&lt;Super&gt;KP_1" type="string" value="python3 &quot;/home/coinbr/.config/shortcuts/bring_current_window_and_focus_to_workspace_x.py&quot; 1"/>
      <property name="&lt;Primary&gt;&lt;Alt&gt;&lt;Super&gt;KP_5" type="string" value="python3 &quot;/home/coinbr/.config/shortcuts/bring_current_window_and_focus_to_workspace_x.py&quot; 5"/>
      <property name="&lt;Primary&gt;&lt;Alt&gt;&lt;Super&gt;KP_3" type="string" value="python3 &quot;/home/coinbr/.config/shortcuts/bring_current_window_and_focus_to_workspace_x.py&quot; 3"/>
      <property name="&lt;Primary&gt;&lt;Alt&gt;&lt;Super&gt;KP_2" type="string" value="python3 &quot;/home/coinbr/.config/shortcuts/bring_current_window_and_focus_to_workspace_x.py&quot; 2"/>
      <property name="&lt;Primary&gt;&lt;Alt&gt;&lt;Super&gt;KP_4" type="string" value="python3 &quot;/home/coinbr/.config/shortcuts/bring_current_window_and_focus_to_workspace_x.py&quot; 4"/>
      <property name="&lt;Primary&gt;&lt;Alt&gt;&lt;Super&gt;KP_6" type="string" value="python3 &quot;/home/coinbr/.config/shortcuts/bring_current_window_and_focus_to_workspace_x.py&quot; 6"/>
      <property name="&lt;Primary&gt;&lt;Alt&gt;&lt;Super&gt;KP_7" type="string" value="python3 &quot;/home/coinbr/.config/shortcuts/bring_current_window_and_focus_to_workspace_x.py&quot; 7"/>
      <property name="&lt;Primary&gt;&lt;Alt&gt;&lt;Super&gt;KP_8" type="string" value="python3 &quot;/home/coinbr/.config/shortcuts/bring_current_window_and_focus_to_workspace_x.py&quot; 8"/>
      <property name="&lt;Primary&gt;&lt;Alt&gt;&lt;Super&gt;KP_9" type="string" value="python3 &quot;/home/coinbr/.config/shortcuts/bring_current_window_and_focus_to_workspace_x.py&quot; 9"/>
      <property name="&lt;Primary&gt;&lt;Alt&gt;&lt;Super&gt;KP_Multiply" type="string" value="python3 &quot;/home/coinbr/.config/shortcuts/bring_current_window_and_focus_to_workspace_x.py&quot; multiply"/>
      <property name="&lt;Super&gt;XF86Ungrab" type="string" value="python3 &quot;/home/coinbr/.config/shortcuts/bring_current_window_and_focus_to_workspace_x.py&quot; slash"/>
`

