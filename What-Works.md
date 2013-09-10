[<- Back to the Wiki](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki)

This page is meant to tell end-users and developers what currently works. If something here claims to work but doesn't from your experience, [report a bug](https://github.com/JISyed/Unity-XboxCtrlrInput/issues/new).

## Software Compatibility

* The code in [`XboxCtrlrInput.cs`](https://github.com/JISyed/Unity-XboxCtrlrInput/blob/master/XboxCtrlrInput/Assets/XboxCtrlrInputPackage/XboxCtrlrInput.cs) should work in Unity 4.x and above. 
* It might work in previous versions as long as they support joystick input.
* The [example project](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/The-Example-Unity-Project) requires Unity 4.2 or above (mostly due to the free text asset serialization).
* This class was mostly designed for desktop OS games in mind (Mac/Windows/Linux). This probably won't work for console or mobile development.  

## Mappings

### Input Map

![XboxInputMap](https://upload.wikimedia.org/wikipedia/commons/thumb/b/b0/XboxControllerAllLabels.svg/750px-XboxControllerAllLabels.svg.png)

* Purple labels are [buttons](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/XboxButton)
* Orange labels are [axis](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/XboxDPad)
* Cyan labels are [D-Pad directions](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/XboxAxis)

### Environment Key
* **E** = Unity Editor
* **W** = Web Player
* **P32** = Native Unity 32-bit Player
* **P64** = Native Unity 64-bit Player

### Windows

##### Buttons

* A, B, X, Y ( **E**, **W**, **P32**, **P64** )
* Start and Back ( **E**, **W**, **P32**, **P64** )
* LeftStick pressing ( **E**, **W**, **P32**, **P64** )
* RightStick pressing ( **E**, **W**, **P32**, **P64** )
* LeftBumper ( **E**, **W**, **P32**, **P64** )
* RightBumper ( **E**, **W**, **P32**, **P64** )


##### Axis

* LeftStickX ( **E**, **W**, **P32**, **P64** )
* LeftStickY ( **E**, **W**, **P32**, **P64** )
* RightStickX ( **E**, **W**, **P32**, **P64** )
* RightStickY ( **E**, **W**, **P32**, **P64** )
* LeftTrigger ( **E**, **W**, **P32**, **P64** )
* RightTrigger ( **E**, **W**, **P32**, **P64** )

##### D-Pad

* Up ( **E**, **W**, **P32**, **P64** )
* Down ( **E**, **W**, **P32**, **P64** )
* Left ( **E**, **W**, **P32**, **P64** )
* Right ( **E**, **W**, **P32**, **P64** )


### Mac OSX

**Note:** Input in native 64-bit builds not working. See [Issue #1](https://github.com/JISyed/Unity-XboxCtrlrInput/issues/1).

##### Buttons

* A, B, X, Y ( **E**, **W**, **P32** )
* Start and Back ( **E**, **W**, **P32** )
* LeftStick pressing ( **E**, **W**, **P32** )
* RightStick pressing ( **E**, **W**, **P32** )
* LeftBumper ( **E**, **W**, **P32** )
* RightBumper ( **E**, **W**, **P32** )


##### Axis

* LeftStickX ( **E**, **W**, **P32** )
* LeftStickY ( **E**, **W**, **P32** )
* RightStickX ( **E**, **W**, **P32** )
* RightStickY ( **E**, **W**, **P32** )
* LeftTrigger ( **E**, **W**, **P32** )
* RightTrigger ( **E**, **W**, **P32** )

##### D-Pad

* Up ( **E**, **W**, **P32** )
* Down ( **E**, **W**, **P32** )
* Left ( **E**, **W**, **P32** )
* Right ( **E**, **W**, **P32** )


### Linux (Ubuntu 13.04 with default Xpad drivers)

**Note:** Unity Linux Player's input mapping isn't completely figured out yet. See [Issue #3](https://github.com/JISyed/Unity-XboxCtrlrInput/issues/3)

##### Buttons

* A, B, X, Y ( **P32**, **P64** )
* Start and Back ( **P32**, **P64** )
* LeftStick pressing ( **P32**, **P64** )
* RightStick pressing ( **P32**, **P64** )
* LeftBumper ( **P32**, **P64** )
* RightBumper ( **P32**, **P64** )


##### Axis

* LeftStickX ( **P32**, **P64** )
* LeftStickY ( **P32**, **P64** )
* RightStickX ( **P32**, **P64** )
* RightStickY ( **P32** **P64** )
* LeftTrigger ( **P32**, **P64** )
* RightTrigger ( **P32**, **P64** )


##### D-Pad

* **Note:** *Currently testing with Wired Xbox Controller.*
* Up ( **P32**, **P64** )
* Down ( **P32**, **P64** )
* Left ( **P32**, **P64** )
* Right ( **P32**, **P64** )


## Multiplayer Input

This is a list of multiplayer (and single player) features for getting joystick input. These features have nicknames for future reference.

### Unplug Reliability

* Windows ( **P32**, **P64** )
* Mac ( **E** )
* Linux ()

If a controller gets unplugged and you plug it back in the same port, the controller-to-player mapping should still work. 

* Works on Windows native Unity Player
* Works in Mac editor with any number of joysticks.
* In Mac Web Player, unplugging sometimes swaps controller ID and player ID. 
* *Not* tested in Windows editor.
* Does *not* work in Ubuntu 13.04.

### Controller Number to Player Number Consistency

* Windows ( **E**, **W**, **P32**, **P64**)
* Mac ( **E**, **W**, **P32** )
* Linux ( **P32**, **P64** )

Assuming you ignored the player indicator lights on the Xbox controllers (see [Issue #5](https://github.com/JISyed/Unity-XboxCtrlrInput/issues/5)), the number of controllers plugged in does correspond to the number of players being controlled. 

 * For example, if you plug two controllers in, Player 1 and Player 2 should be able to move. Players 3 and 4 should not move in this example.
 * This feature assumes that no controller was unplugged while the game was open.
 * As mentioned above, you have to ignore the player indicator light on your Xbox 360 controller. [Issue #5](https://github.com/JISyed/Unity-XboxCtrlrInput/issues/5) explains this.

[<- Back to the Wiki](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki)