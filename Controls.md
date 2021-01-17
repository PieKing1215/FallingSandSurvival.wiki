# Controls
All controls are subject to change.

## Ingame
*Active when not on the main menu*<br>

ESC - Open ingame menu

## Player
W or Space - Jump/hover<br>
A - Move left<br>
S - Move right<br>
D - Fall faster

## Free camera 
*Active when there's no player, doesn't work on the main menu*<br>

W or Space - Move up<br>
A - Move left<br>
S - Move right<br>
D - Move down

## Items
ALL ITEMS/RIGIDBODIES - Right click a rigidbody to pick it up. Right click again to drop it.<br>

### Tools
*The dev branch as of right now gives you a VACUUM by default.*<br>
*You can give yourself other items using the Debug Item UI.*<br>
*(note that all of these are subject to changes in name/usage or removal)*<br>
<br>
HAMMER - Makes a "crack" in solid materials. Aim towards a surface, hold left click, drag the mouse opposite of the direction you want it to go, and release.<br>
VACUUM - Hold left click, and it'll suck up any material/rigidbody between the player and the mouse (the materials don't go anywhere right now).<br>
### Old tools that don't work right now
FLUID_CONTAINER - Hold the container in a sand/liquid to pick it up and hold left click to spill it out.<br>
~CHISEL - Left click a rigidbody to open the chisel UI, left click/drag to erase pixels in the rigidbody, ESC to apply the changes.~ (Functionality removed, see commit [b7b8aad](https://github.com/PieKing1215/FallingSandSurvival/commit/b7b8aad473e984045e7000db643f0c8707e0e90e))<br>

## Debug
F3 - Toggle stats overlay (shift+F3 for more)<br>
F4 - Toggle Debug UIs<br>
NUMPAD_0 - Refresh world image<br>
NUMPAD_1 - Recalculate world mesh<br>
NUMPAD_2 - Tick world once<br>
E - Explode at mouse position<br>
C - Carve at mouse position (pixels in a square around the mouse turn into a rigidbody)<br>
R - Place or "bake" all rigidbodies into the world<br>
Ctrl + Space + Move mouse - Draw Material (select material by clicking it in the "Material Selector" debug UI)<br>
Middle mouse + Move mouse - Erase Material<br>
] - Increase draw size<br>
[ - Decrease draw size<br>
P - Toggle player (You *can* do this on the main menu, but I would recommend going into a world so you don't have the main menu UI)