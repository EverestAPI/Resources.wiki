# Debug Map

The *Debug Map* is a vanilla leftover from the game's development, which gives you an overview of an entire map file from inside Celeste,
among other goodies like teleporting to any room or location.

## Setup

The *Debug Map* is accessible by enabling *Debug Mode*.

In vanilla, *Debug Mode* was only accessible by editing the `settings.celeste` file.  
However, Everest lets you change when *Debug Mode* is enabled from its Mod Options section:

- **OFF**: disables *Debug Mode* entirely
- **EVEREST**: enables *Debug Mode* only in Everest
- **ALWAYS**: enables *Debug Mode* in Everest and vanilla Celeste

> [!IMPORTANT]
> If you chose "No" in the prompt where Everest asks you to synchronize vanilla and Everest save files, the **ALWAYS** mode will not work in vanilla,
> as the files are completely split and unaffected by Everest.
> 
> To fix this, you'll need to edit `settings.celeste` inside the `orig/` folder where Celeste is installed.
> You can find the hidden setting near the bottom of the file.
> 
> ![A section of settings.celeste, demonstrating the LaunchInDebugMode and LaunchWithFMODLiveUpdate hidden settings. An XML comment is present below, describing the settings.](https://github.com/user-attachments/assets/58ec0c93-4d0c-42dd-af70-2f25f9a354f4)
> 
> *While there is a statement that "Debug Mode can destroy save files," there are no known cases of that actually happening.*  
> *The only exception is the debug savefile, which can be easily deleted with the `wipedebug` debug command.*
> 
> *The comment is likely a just-in-case measure by ExOK, as Debug Mode wasn't intended to be used by regular users.*
> *Regardless, it is never a bad idea to back up your save files.*

After enabling *Debug Mode*, a restart may be necessary.

![Debug Mode in Everest Mod Options, which is set to Everest](https://github.com/user-attachments/assets/0f5ee43e-2241-4a83-913e-e6d970bced2b)

Then, to open the *Debug Map*, press your *Debug Map* keybinding while inside a map. In vanilla, this would've been hardcoded to <kbd>Tab</kbd>.  
However, Everest removes this limitation and allows you to rebind the key to anything you want. It is <kbd>F6</kbd> by default.

## Usage

After opening the *Debug Map*, you will see an overview of the room. Pictured here is *Forsaken City A-Side*.

![Forsaken City in Debug Map](https://github.com/user-attachments/assets/88feb698-10bb-4114-8429-066b9f3bddc3)

In this mode, you can use your mouse cursor. To change the zoom, use the scroll wheel.  
To pan the camera around, you can:
- Use your movement keys.
- Hold <kbd>Space</kbd>, then left-click and drag your mouse around.
- Click the middle mouse button, and drag your mouse around.

On controller, you can also zoom in/out using the right thumbstick.

Everest explains several keybindings in the bottom right corner.  
Additionally, you can press <kbd>Ctrl</kbd>+<kbd>Space</kbd> to center the camera around `(0, 0)`. Additionally, that will reset the zoom to `6x`.

> [!TIP]
> Position `(0, 0)` is often called the map's ***origin***. It can be found at the point at which the dark blue axes cross.

Each rectangle is a singular room. You can select rooms by left-clicking them.

They can be one of several colors:

1. `#FFFFFF` - White
1. `#F6735E` - Red
1. `#85F65E` - Green
1. `#37D7E3` - Cyan
1. `#376BE3` - Blue
1. `#C337E3` - Purple
1. `#E33773` - Magenta

If a room has an inner cyan border, that means that it is located at the origin.  
Vanilla considers those rooms as *starting rooms*. This is where the game will attempt to place you when entering the map *(excluding checkpoints)*.

> [!NOTE]
> Gray rooms are filler rooms. Filler rooms do not have a spawn point, and cannot be entered.  
> Filler rooms are commonly used near transitions to fill in the otherwise empty space, as seen in the screenshot below.  
> Here, the debug map has been overlaid on top of the actual gameplay.
> 
> ![Transition between room 1 and 2 with Debug Map overlaid on it](https://github.com/user-attachments/assets/d7cf8429-dacb-4a2d-8e47-50c67e4d99df)

### Highlighted Entities

Yellow rectangles indicate jump-throughs. Spawn points are marked as red dots.  
When right-clicking a room, the game will spawn you at the spawn point closest to your cursor position.  
To spawn at the exact location of your cursor, hold <kbd>Shift</kbd> while teleporting.

Pink circles show the location of red strawberries. Holding <kbd>Q</kbd> shows their ID.  
The ID consists of the checkpoint number and the strawberry order, separated by a colon (`:`).  
Together, they determine which strawberry is which when looking at the Pause menu.

Gold circles show keys. Holding <kbd>F1</kbd> shows their order number, though that doesn't serve much purpose.

Green circles show checkpoint entities.

<!-- todo: show image of those entities in debug mode -->

### Heading Text

The heading on the top shows the current map name in the top left corner, and the current mode in the top right corner.  
Modes can be `Normal`, `BSide` or `CSide`.

If you have one or more rooms selected, then instead of the above, the amount of selected rooms can be seen in the top left corner.

If you are hovering over a room, its name will be shown in the top left corner.  
Additionally its dimensions, position and position &times; 8 will be shown in the top right corner.
Room positions are counted from their top left corner.

If more than one room is being hovered, the text in the top left corner will show how many rooms are being hovered.

### Editing

The *Debug Map* also comes with functionality to edit maps.  
However, **changes will not be saved**, as the contents of the `Save` and `SaveAndReload` methods has been removed.

You can move rooms by clicking and dragging them around. Hold <kbd>Ctrl</kbd> while clicking to select multiple rooms.  
The room you're moving will snap to nearby rooms, *unless* <kbd>Left Alt</kbd> is held.  
If two rooms are overlapping, they will blink red.

You can also make a selection by clicking the cursor on empty space and dragging around.  
Holding <kbd>Ctrl</kbd> while doing so toggles whether the room is selected or not.

Holding <kbd>F</kbd> allows you to add or remove filler rooms, by left-clicking or right-clicking respectively.  
Filler rooms can be resized by clicking and dragging the orange rectangle.

You can recolor rooms by selecting them and pressing the numbers on the number row *(not number pad)*.  
See the list above for the available colors.

<kbd>Ctrl</kbd>+<kbd>A</kbd> selects all rooms.  
<kbd>Ctrl</kbd>+<kbd>Z</kbd> undoes the previous action.  
<kbd>Ctrl</kbd>+<kbd>Y</kbd> *would've* redone the previous action, but due to a bug, it crashes the game.

Finally, pressing <kbd>F1</kbd> or <kbd>Ctrl</kbd>+<kbd>S</kbd> *would've* saved the changes to disk, but for reasons mentioned earlier, it does nothing instead.
