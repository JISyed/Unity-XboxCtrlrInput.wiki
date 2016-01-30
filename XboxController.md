[<- Back to Coding References](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/Coding-Reference)

### Description

`enum XboxButton` identifies the different players that are plugged into the computer.

 - `XboxButton.First` corresponds to Player 1
 - `XboxButton.Second` corresponds to player 2
 - `XboxButton.Third` corresponds to player 3
 - `XboxButton.Fourth` corresponds to player 4
 - `XboxButton.All` corresponds to any player. This is recommended for single player games.


### Contents

```csharp
public enum XboxButton
{
    All = 0,
    First = 1,
    Second = 2,
    Third = 3,
    Fourth = 4
}
```
