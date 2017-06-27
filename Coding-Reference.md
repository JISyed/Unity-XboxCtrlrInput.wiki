[<- Back to the Wiki](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki)

This page features all the enumerations and classes that exist in the `XboxCtrlrInput` namespace.

### Enumerations

These enumerations exist in the `XboxCtrlrInput` namespace and are used to identify the different inputs of an Xbox 360 controller.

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
  <tr>
    <th><code><a href="https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/XboxController">XboxController</code></a></th><td>Used to identify the controller number (aka player number).</td>
  </tr>
</table>

### The XCI Class

The XCI class is responsible for retrieving input from an Xbox 360 controller given a particular method and its parameters. The class contains the following:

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
    <th><code><a href="https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/GetDPad">GetDPad()</code></a></th><td>Returns true if the specified D-Pad direction is held down.</td>
  </tr>

<tr>
    <th><code><a href="https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/GetDPadDown">GetDPadDown()</code></a></th><td>Returns true if the specified D-Pad direction starts to press down (not held down).</td>
  </tr>

<tr>
    <th><code><a href="https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/GetDPadUp">GetDPadUp()</code></a></th><td>Returns true if the specified D-Pad direction is released.</td>
  </tr>

  <tr>
    <th><code><a href="https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/GetAxis">GetAxis()</code></a></th><td>Returns the analog number of the specified axis.</td>
  </tr>
  <tr>
    <th><code><a href="https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/GetAxisRaw">GetAxisRaw()</code></a></th><td>Returns the analog number of the specified axis without Unity's smoothing filter.</td>
  </tr>
<tr>
    <th><code><a href="https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/GetNumPluggedCtrlrs">GetNumPluggedCtrlrs()</code></a></th><td>Returns the number of Xbox controllers plugged to the computer.</td>
  </tr>
<tr>
    <th><code><a href="https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/IsPluggedIn">IsPluggedIn()</code></a></th><td>WINDOWS ONLY! Checks if a specified controller is plugged in.</td>
  </tr>
<tr>
    <th><code>DEBUG_LogControllerNames()</code></th><td>DEBUG function. Log all controller names to Unity's console.</td>
  </tr>
</table>

### Input Map

![XboxInputMap](https://upload.wikimedia.org/wikipedia/commons/thumb/b/b0/XboxControllerAllLabels.svg/750px-XboxControllerAllLabels.svg.png)

This is a map of all the inputs that `XboxCtrlrInput` intends on supporting. The purple labels are [buttons](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/XboxButton), the orange labels are [axis](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/XboxAxis), and the cyan labels are the [D-Pad directions](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/XboxDPad).

[<- Back to the Wiki](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki)