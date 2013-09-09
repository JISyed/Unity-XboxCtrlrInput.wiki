# XboxCtrlrInput Documentation

### Description

`XboxCtrlrInput` is a wrapper written in C# for Unity3D that handles Xbox 360 controller input. It's used in the same way as Unity's [`Input`](http://docs.unity3d.com/Documentation/ScriptReference/Input.html) class. The goals of `XboxCtrlrInput` are:

1.   To be able to make simple calls to Xbox controller input that works on Mac, Windows, and Linux (Ubuntu),
2.   And to be able to handle multiple Xbox controllers that works as you expect.

[`XboxCtrlrInput.cs`](https://github.com/JISyed/Unity-XboxCtrlrInput/blob/master/XboxCtrlrInput/Assets/XboxCtrlrInputPackage/XboxCtrlrInput.cs) itself is not a Unity script and thus does not need to be attached to any GameObject, since it contains no [`MonoBehavior`](http://docs.unity3d.com/Documentation/ScriptReference/MonoBehaviour.html)s. Unity's `Input` class works in a similar way. `XboxCtrlrInput` should work on older versions of Unity that support joystick input.  


### How to Use

**Note for Mac users:** Be sure to install the latest version of the [Tattie Bogle drivers](http://tattiebogle.net/index.php/ProjectRoot/Xbox360Controller/OsxDriver).

**Note for Linux users:** All of my Linux testing was done on Ubuntu 13.04 64-bit. To test 32-bit Unity builds on a 64-bit OS, I ran `sudo apt-get install ia32-libs` in a terminal. I am using the default Xbox controller driver that came with Ubuntu, which is known as [xpad](http://lxr.free-electrons.com/source/drivers/input/joystick/xpad.c). I could not get Unity builds to cooperate with [xboxdrv](http://pingus.seul.org/~grumbel/xboxdrv/). Your milage may vary.

1. Download the [XboxCtrlrInput C# file](https://raw.github.com/JISyed/Unity-XboxCtrlrInput/master/XboxCtrlrInput/Assets/XboxCtrlrInputPackage/XboxCtrlrInput.cs) (Right Click -> Save As...) and then put it into your Unity project under the [`Assets/`](https://github.com/JISyed/Unity-XboxCtrlrInput/tree/master/XboxCtrlrInput/Assets) folder. It can be anywhere in that folder.

2. Next, take the a copy of Unity's Input Manager (either as a [text asset](https://raw.github.com/JISyed/Unity-XboxCtrlrInput/master/XboxCtrlrInput/Assets/XboxCtrlrInputPackage/InputManager%20Copies/InputManagerText.asset) or as a [binary asset](https://github.com/JISyed/Unity-XboxCtrlrInput/raw/master/XboxCtrlrInput/Assets/XboxCtrlrInputPackage/InputManager%20Copies/InputManagerBinary.asset) ) (Right Click -> Save As...). If you're using the free version of Unity 4.1 or older, be sure to download the binary copy. Place the copy into your project's [`/ProjectSettings`](https://github.com/JISyed/Unity-XboxCtrlrInput/tree/master/XboxCtrlrInput/ProjectSettings) folder. Then rename it `InputManager.asset`, this will replace the original file that was there. 

3. For any C# script where you want to Xbox input, place `using XboxCtrlrInput;` at the top of the script under `using UnityEngine;`.

4. The `XboxCtrlrInput` namespace includes the class `XCI`, which you will use to get Xbox input, such as:
```csharp
bool didPressA = XCI.GetButton(XboxButton.A);
```


### Software Compatibility

* The code in [`XboxCtrlrInput.cs`](https://github.com/JISyed/Unity-XboxCtrlrInput/blob/master/XboxCtrlrInput/Assets/XboxCtrlrInputPackage/XboxCtrlrInput.cs) should work in Unity 4.x and above. 
* It might work in previous versions as long as they support joystick input.
* The example project requires Unity 4.2 or above (mostly due to the free text asset serialization).
* This class was mostly designed for desktop OS games in mind (Mac/Windows/Linux). This probably won't work for console or mobile development.  

### What Works?

If you want to find out what currently works (such as button mappings), refer to the [What Works](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/What-Works) page.

### Issues

Please refer to the [Issues page](https://github.com/JISyed/Unity-XboxCtrlrInput/issues) for the latest issues.  


### About the Example Unity Project

The `XboxCtrlrInput` repo includes the necessary files to get Xbox input in Unity, as mentioned in "How To Use" section above. It also includes an example Unity project for demoing the capabilities. Although the essential `XboxCtrlrInput` files should work in older versions of Unity, the demo project requires Unity 4.2 or above because it makes use of features that became free in Unity 4.2, including text serialization and shadow rendering.

Get comprehensive information about what's in the demo the [Example Unity Project](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/The-Example-Unity-Project) page.

![ExampleProjectScreenshot](http://jibransyed.files.wordpress.com/2013/09/screen-shot-2013-09-09-at-3-24-24-pm.png?w=400)

### Coding Reference

For code documentation, including information about the included enumerations and methods, check out the [Coding Reference](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/Coding-Reference) page.