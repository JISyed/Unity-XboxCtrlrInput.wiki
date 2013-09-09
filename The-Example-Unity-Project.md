### Intro

The example project provided in the repo demonstrates the capabilities of `XboxCtrlrInput`. The demo project requires Unity 4.2 or above because it makes use of features that became free in Unity 4.2, including text serialization and shadow rendering. It's located in the [`/XboxCtrlrInput`](https://github.com/JISyed/Unity-XboxCtrlrInput/tree/master/XboxCtrlrInput) folder, so when opening the project from Unity, select this folder.

![ExampleDemoScreenshot](http://jibransyed.files.wordpress.com/2013/09/screen-shot-2013-09-09-at-3-24-24-pm.png?w=600)

### Contents

The demo includes a scene with four players that are colored by their player number. Player 1 is red, Player 2 is green, Player 3 is blue, and Player 4 is yellow. They all use the same script [`MovePlayer.cs`](https://github.com/JISyed/Unity-XboxCtrlrInput/blob/master/XboxCtrlrInput/Assets/XboxCtrlrInputPackage/Test%20Level%20Scripts/MovePlayer.cs), which uses `XboxCtrlrInput` to get Xbox controller input. If any player falls off the platform, the level will restart. Players can fire different kinds of bullets depending on what buttons are pressed.

It must be noted that this demo has no real gameplay in it. It solely demonstrates `XboxCtrlrInput` as an interactive tech demo. For example, bullets don't do anything except travel in a straight line for usually 3 seconds before getting destroyed.