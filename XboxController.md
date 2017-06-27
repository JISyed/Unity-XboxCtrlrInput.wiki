[<- Back to Coding References](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/Coding-Reference)

### Description

`enum XboxController` identifies the different players that are plugged into the computer.

 - `XboxController.First` corresponds to Player 1
 - `XboxController.Second` corresponds to player 2
 - `XboxController.Third` corresponds to player 3
 - `XboxController.Fourth` corresponds to player 4
 - `XboxController.Any` corresponds to any player. This is recommended for single player games.

DEPRECATED:
 - `XboxController.All` corresponds to any player. This is deprecated. Use `XboxController.Any` instead.
 


### Contents

```csharp
public enum XboxButton
{
    [System.Obsolete]
    All = 0,

    Any = 0,
    First = 1,
    Second = 2,
    Third = 3,
    Fourth = 4
}
```
