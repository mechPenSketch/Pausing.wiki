
The "\pause_assets" folder has the following files:

#### PauseBg.gd
PauseBg handles all pause screen functions such as continuing the game and switching panels. It has `np_panels`, an Array of NodePaths that lists the menu panels it has.

Using the Control Node ColorRect sounds ideals as its color can be directly set in the Inspector, but in projects using more than one scenes, Panels' styles can be shared across a single theme.

#### PauseRes.tres
This resource file handles the style of the whole pausing system.

When it comes to Styles for Buttons, Focus should contain StyleBoxEmpty (if left blank, the focused button will be outlined in blue) while Hover should have a stylebox, as the latter is the one that will be used when a button gets focused.

#### MenuPanel.gd
MenuPanel lists the buttons it has, connecting them to its parent PauseBg when it comes to pressing. This is done through a Dictionary, `button_effects`.
In the Inspector, you can add its buttons' NodePath as a key. The value can be either a NodePath of another menu panel, or the following Strings:
* _continue_game
* _quit_game

If a NodePath is stored as a value, the pause background will switch to the respective panel. The first button gets focused.

#### NavBtn.gd
Buttons as children of menu panels have scripts attached to them. With this script, a button will get focused when hovered.

#### NavBtnArrowed.gd
A counterpart of NavBtn.gd that is to be attached to a ToolButton, a button that comprises of text only as well as a shared arrow cursor that positions to the one that is focused. More details will be added in a future update when it's implemented proper.