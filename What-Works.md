[<- Back to Wiki](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki)

This page is meant to tell end-users and developers what currently works. If something here claims to work but doesn't from your experience, [report a bug](https://github.com/JISyed/Unity-XboxCtrlrInput/issues/new).

## Mappings

### Input Map

![XboxInputMap](https://upload.wikimedia.org/wikipedia/commons/thumb/b/b0/XboxControllerAllLabels.svg/750px-XboxControllerAllLabels.svg.png)

### Windows

##### Buttons

* A, B, X, Y ( *In Editor* )
* Start and Back ( *In Editor* )
* LeftStick pressing ( *In Editor* )
* RightStick pressing ( *In Editor* )
* LeftBumper ( *In Editor* )
* RightBumper ( *In Editor* )


##### Axis

* LeftStickX ( *In Editor* )
* LeftStickY ( *In Editor* )
* RightStickX ( *In Editor* )
* RightStickY ( *In Editor* )
* LeftTrigger ( *In Editor* ) ( **Only with single-player input.** See [Issue #4](https://github.com/JISyed/Unity-XboxCtrlrInput/issues/4))
* RightTrigger ( *In Editor* ) ( **Only with single-player input.** See [Issue #4](https://github.com/JISyed/Unity-XboxCtrlrInput/issues/4))

##### D-Pad

* Up ( *In Editor* )
* Down ( *In Editor* )
* Left ( *In Editor* )
* Right ( *In Editor* )


### Mac OSX

##### Buttons

Coming soon.

##### Axis

Coming soon.

##### D-Pad

Coming soon.


### Linux (Mostly Ubuntu)

##### Buttons

Coming soon.

##### Axis

Coming soon.

##### D-Pad

Coming soon.


## Multiplayer Input

* In the Unity player (i.e. a build), if a controller get's unplugged and you plug it back in the same port, the controller-to-player mapping should still work. Only tested with a native Windows build so far. *Not* tested in the editor.
* Assuming you ignored the player indicator lights on the Xbox controllers (see [Issue #5](https://github.com/JISyed/Unity-XboxCtrlrInput/issues/5)), the number of controllers plugged in does correspond to the number of players being controlled. For example, if you plug two controllers in, Player 1 and Player 2 should be able to move. Players 3 and 4 should not move in this example.

[<- Back to Wiki](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki)