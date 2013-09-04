# XboxCtrlrInput Documentation

_This wiki is currently a work in progress._

### Description

Coming soon.

### How to Use

**On Mac:** Be sure to install [Tattie Bogle drivers](http://tattiebogle.net/index.php/ProjectRoot/Xbox360Controller/OsxDriver).

### Compatibility

* Should work in Unity 4.x and above. 
* Might work in previous versions as long as they support joystick input (like `Keycode.JoystickButton0`).
* Example project requires Unity 4.2 or above.
* This class was mostly designed for desktop/laptop games in mind. This is not for console or mobile development.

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

Coming soon.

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