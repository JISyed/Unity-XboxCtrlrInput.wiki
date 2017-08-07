![icon](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1b/Xbox_Controller.svg/200px-Xbox_Controller.svg.png)
# XboxCtrlrInput Wiki

`XboxCtrlrInput` is a Xbox input wrapper for Unity3D written in C#. It contains a static class called [`XCI`](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/Coding-Reference#the-xci-class) that is used to get input from an Xbox controller.

### Description

For a introductory description of `XboxCtrlrInput`, refer to the [Description](https://github.com/JISyed/Unity-XboxCtrlrInput#decription) and [Goals](https://github.com/JISyed/Unity-XboxCtrlrInput#goals) section of the Readme.

### How to Use

For a step-by-step explanation on how to use `XboxCtrlrInput`, refer to the [How to Use](https://github.com/JISyed/Unity-XboxCtrlrInput#how-to-use) section of the Readme.

### Coding Reference

For code documentation, including information about the included enumerations and methods, check out the [Coding Reference](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/Coding-Reference) wiki page. A diagram showing all the labeled Xbox inputs can also be found there.

### What Works?

If you want to find out what currently works (such as button mappings), refer to the [What Works](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/What-Works) wiki page. Compatibility information can also be found there.

**XboxCtrlrInput & Vibration:**

Because XboxCtrlrInput is targeted at Windows, macOS, and Linux, its goal is to have as many features in common as possible. In brief, controller vibration output (or just "vibration" for short) is only natively available on Windows, and only through the underlying [XInput.NET](https://github.com/speps/XInputDotNet) API.

Because of this, XboxCtrlrInput doesn't support vibration on any platform. The only way for such support to exist is that someone has to make Xbox Controller vibration API for macOS and Linux, in C#, to be able to access such a feature. I don't work that deep into input APIs and thus am not capable of doing that.

However, because XboxCtlrInput is open-source, developers could add such functionality for their own projects on Windows. This requires you to understand XCI and XInput.NET methods for accessing the vibration motors.

### Issues

Please refer to the repo's [Issues](https://github.com/JISyed/Unity-XboxCtrlrInput/issues) section for the latest issues.  


### About the Example Unity Project

The `XboxCtrlrInput` repo includes the necessary files to get Xbox input in Unity, as mentioned in the [How to Use](https://github.com/JISyed/Unity-XboxCtrlrInput#how-to-use) section of the Readme. The repo also includes an example Unity project for demoing the capabilities. Although the essential `XboxCtrlrInput` files should work in older versions of Unity, the demo project requires Unity 4.3 or above because it makes use of features that became free in Unity 4.2, including text serialization and shadow rendering.

Get comprehensive information about what's in the demo the [Example Unity Project](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/The-Example-Unity-Project) wiki page.

![ExampleProjectScreenshot](http://jibransyed.files.wordpress.com/2013/09/screen-shot-2013-09-09-at-3-24-24-pm.png?w=400)

### License

Everything in this repo is Public Domain. Read [`UNLICENSE.md`](https://github.com/JISyed/Unity-XboxCtrlrInput/blob/master/UNLICENSE.md) for more information.