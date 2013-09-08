# XboxCtrlrInput Documentation

### Description

`XboxCtrlrInput` is a C# class for Unity3D that handles Xbox 360 controller input. It's used in the same way as Unity's [`Input`](http://docs.unity3d.com/Documentation/ScriptReference/Input.html) class. The goals of `XboxCtrlrInput` are:

1.   To be able to make simple calls to Xbox controller input that works on Mac, Windows, and Linux (Ubuntu),
2.   And to be able to handle multiple Xbox controllers that works as you expect.

`XboxCtrlrInput.cs` itself is not a Unity script and thus does not need to be attached to any GameObject. Unity's `Input` class works in a similar way. Also like `Input`, you cannot inherit from `XboxCtrlrInput` because it's a sealed class. `XboxCtrlrInput` should work on older versions of Unity that support joystick input.  


### How to Use

Download the [XboxCtrlrInput class file](https://github.com/JISyed/Unity-XboxCtrlrInput/blob/master/XboxCtrlrInput/Assets/XboxCtrlrInputPackage/XboxCtrlrInput.cs) and then put it into your Unity project under the `Assets/` folder. It can be anywhere in that folder.

Next, take the [copy of the Unity Input Manager](https://github.com/JISyed/Unity-XboxCtrlrInput/blob/master/XboxCtrlrInput/Assets/XboxCtrlrInputPackage/InputManagerCopy.txt) and replace the contents of your project's `/ProjectSettings/InputManager.asset` with the contents of the copy.

It's not a [`MonoBehavior`](http://docs.unity3d.com/Documentation/ScriptReference/MonoBehaviour.html), so no need to attach it like a script.

**Note for Mac users:** Be sure to install [Tattie Bogle drivers](http://tattiebogle.net/index.php/ProjectRoot/Xbox360Controller/OsxDriver).  

**Note for Linux users:** Instructions for getting the Wireless Xbox Controller to work on Ubuntu can be found on [this Ubuntu Answers post](http://askubuntu.com/questions/165210/how-do-i-get-a-wireless-xbox-360-controller-working).

Better setup instructions coming soon.


### Software Compatibility

* The code in `XboxCtrlrInput.cs` should work in Unity 4.x and above. 
* It might work in previous versions as long as they support joystick input.
* The example project requires Unity 4.2 or above (mostly due to the free text asset serialization).
* This class was mostly designed for desktop OS games in mind (Mac/Windows/Linux). This probably won't work for console or mobile development.  

### What Works

If you want to find out what currently works (such as button mappings), refer to the [What Works](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/What-Works) page.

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