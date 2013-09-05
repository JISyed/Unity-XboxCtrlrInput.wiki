# XboxCtrlrInput Documentation

_This wiki is currently a work in progress._

### Description

`XboxCtrlrInput` is a C# class for Unity3D that handles Xbox 360 controller input. It's used in the same way as Unity's `Input` class. The goals of `XboxCtrlrInput` are:

1.   To be able to make simple calls to Xbox controller input that works on Mac, Windows, and Linux (Ubuntu),
2.   And to be able to handle multiple Xbox controllers that works as you expect.

`XboxCtrlrInput.cs` itself is not a Unity script and thus does not need to be attached to any GameObject. Unity's `Input` class works in a similar way. Also like `Input`, you cannot inherit from `XboxCtrlrInput` because it's a sealed class. `XboxCtrlrInput` should work on older versions of Unity that support joystick input.

### How to Use

...

**Note for Mac users:** Be sure to install [Tattie Bogle drivers](http://tattiebogle.net/index.php/ProjectRoot/Xbox360Controller/OsxDriver).

### Compatibility

* Should work in Unity 4.x and above. 
* Might work in previous versions as long as they support joystick input (like `Keycode.JoystickButton0`).
* Example project requires Unity 4.2 or above.
* This class was mostly designed for desktop/laptop games in mind. This is not for console or mobile development.

### Issues

Please refer to the [Issues page](https://github.com/JISyed/Unity-XboxCtrlrInput/issues) for the latest issues.

### Reference

#### Enumerations

<table>
  <tr>
    <th><code><a href="https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/XboxButton">XboxButton</a></code></th><td>Used to identify different Xbox buttons.</td>
  </tr>
  <tr>
    <th><code><a href="https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/XboxDPad">XboxDPad</code></a></th><td>Used to refer to the four D-Pad directions.</td>
  </tr>
  <tr>
    <th><code><a href="https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/XboxAxis">XboxAxis</code></a></th><td>Used to identify all of the Xbox's analog inputs.</td>
  </tr>
</table>

#### Static Variables

There are none, as of yet anyway.

#### Static Functions

<table>
  <tr>
    <th><code><a href="https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/GetButton">GetButton()</a></code></th><td>Returns true if the specified button is held down.</td>
  </tr>
  <tr>
    <th><code><a href="https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/GetButtonDown">GetButtonDown()</code></a></th><td>Returns true at the frame the specified button starts to press down (not held down).</td>
  </tr>
  <tr>
    <th><code><a href="https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/GetButtonUp">GetButtonUp()</code></a></th><td>Returns true at the frame the specified button is released.</td>
  </tr>
  <tr>
    <th><code><a href="https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/GetDPad">GetDPad()</code></a></th><td>Returns true if the specified D-Pad direction is pressed down.</td>
  </tr>
  <tr>
    <th><code><a href="https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/GetAxis">GetAxis()</code></a></th><td>Returns the analog number of the specified axis.</td>
  </tr>
  <tr>
    <th><code><a href="https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/GetAxisRaw">GetAxisRaw()</code></a></th><td>Returns the analog number of the specified axis without Unity's smoothing filter.</td>
  </tr>
</table>