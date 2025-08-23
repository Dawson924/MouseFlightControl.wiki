## Getting Started

* [Basic Concepts](https://github.com/Dawson924/MouseFlightControl/wiki/English#basic-concepts)
* [Assigning Virtual Axes](https://github.com/Dawson924/MouseFlightControl/wiki/English#assigning-virtual-axes)
* [Freelook](https://github.com/Dawson924/MouseFlightControl/wiki/English#freelook)
* [Selecting Controllers](https://github.com/Dawson924/MouseFlightControl/wiki/English#selecting-controllers)
* [Key Bindings](https://github.com/Dawson924/MouseFlightControl/wiki/English#key-bindings)


## Basic Concepts

In theory, this software works with any flight sim that supports axis devices and has clickable cockpits (to free up the mouse for controls) – think DCS, X-Plane, Microsoft Flight Simulator, etc. It won’t work with games like War Thunder, where the mouse is already captured by the game for its own control and view movement.

Take DCS as an example: the mouse has two main uses there – moving the view or turning into a yellow cursor to click cockpit controls (same for other games with clickable cockpits). The idea behind this software is to let you handle everything – flight controls, view movement, cockpit clicks, and HOTAS functions – using just that cursor mode. Here’s how each feature works:

**Note**: All the mouse functions below only work when the program is active (toggle with the `~` key by default). When control is off, your mouse acts normally, and sensitivity resets to default.

- **Flight Controls**: The center of your screen is the joystick’s neutral position. Screen width maps to the X-axis (roll), and screen height maps to the Y-axis (pitch). No need to stress about precise centering – on screens 24 inches or larger, any position near the center counts as neutral. (Honestly, it even feels better than some physical joysticks for helicopters that don’t need constant centering.)
- **Freelook**: When you press the freelook key (Tab by default), the screen center becomes your view’s neutral point. Just like with flight controls, moving the mouse to the left edge makes you look left, top edge makes you look up, and so on.
- **Cockpit Clicks**: You can click cockpit controls while freelook is active. Alternatively, you can move the view to where you need, turn off control to click, then turn control back on to recenter the view.
- **HOTAS Buttons**: When control is active, mouse buttons (left, right, middle, and the two side buttons) map to joystick buttons (JOY_BTN 1~5). This lets you bind things like cannon fire or weapon releases to your mouse without using DCS’s own bindings. When control is off, the mouse acts normally again – handy since some functions can’t be bound to mouse buttons in-game. Also, mouse clicks don’t trigger virtual joystick buttons when freelook is active, making it easier to click cockpit controls.


## Assigning Virtual Axes
  - X: Roll
  - Y: Pitch
  - Z: Throttle
  - RZ: Rudder
  - RX: Camera horizontal view
  - RY: Camera vertical view
  - SL0: Camera zoom in/out

We highly recommend setting the "Saturation Y" for RX and RY to around 38 and 50, respectively, in the axis settings. This makes freelook feel more natural: when the mouse is halfway between the center and edge, your view will point directly to the side; at the edge, you’ll look halfway back.  
It also makes using the Apache’s helmet-mounted gun sight more precise. Skipping this might make freelook too sensitive.


## Freelook

Freelook has two modes, depending on whether "Freelook Auto-Center" is enabled. By default, it’s off – with it off, your view stays where you left it until you press freelook again or recenter. When enabled, it acts like freelook in FPS games, snapping back to center when you release the key.  

The view recenter key resets both your head position and FOV to your set value (90 by default). If you only want to recenter your head without changing FOV, hold the freelook key while pressing the control recenter key.  

If freelook feels too sensitive, find the RX (horizontal) and RY (vertical) axes in tune settings and adjust their Y-axis Saturation as suggested above.


## Selecting Controllers

Controllers let you customize your input style. Here are the two available modes:

- **Fixed-Wing Mode**: Mouse wheel up/down controls the *throttle axis*.

- **Helicopter Mode**: Keyboard W/S controls the *collective*, and A/D controls the *rudder*. Press X to reset the rudder position; press Z to zero out the collective (remember to hit this before reslot – you don’t want to spawn into a new helo with full collective!).  
Note: The rudder doesn’t auto-center, just like real helicopters (no centering springs). If you’ve flown the Ka-50, you’ll know why this is necessary😂.


## Key Bindings

**Keyboard key to string mappings**:
- SHIFT: "shift"
- CONTROL: "ctrl"
- MENU: "alt"
- SPACE: "space"
- RETURN: "enter"
- ESCAPE: "esc"
- TAB: "tab"
- CAPITAL: "capslock"
- BACK: "backspace"
- INSERT: "insert"
- DELETE: "delete"
- HOME: "home"
- END: "end"
- PRIOR: "pageup"
- NEXT: "pagedown"
- LWIN: "win"
- UP: "up"
- DOWN: "down"
- LEFT: "left"
- RIGHT: "right"
- F1: "f1"
- F2: "f2"
- F3: "f3"
- F4: "f4"
- F5: "f5"
- F6: "f6"
- F7: "f7"
- F8: "f8"
- F9: "f9"
- F10: "f10"
- F11: "f11"
- F12: "f12"

**Mouse button to string mappings**:
- Left click: "LMB"
- Right click: "RMB"
- Middle click: "MMB"
- Side button 1: "XMB1"
- Side button 2: "XMB2"