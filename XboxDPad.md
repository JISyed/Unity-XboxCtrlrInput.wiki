[<- Back to Coding References](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/Coding-Reference)

### Description

`enum XboxDPad` contains the four directions of the Xbox D-Pad. They have an enumeration of their own because different operation systems treat D-Pad input differently. For example, on Windows, the D-Pad is composed of two axis, while on Mac it's four buttons. It's exclusively used with the function [`GetDPad()`](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/GetDPad).

### Contents

```csharp
enum XboxDPad
{
    Up,
    Down,
    Left,
    Right
}
```

### D-Pad Map

![DPadMap](https://upload.wikimedia.org/wikipedia/commons/thumb/9/91/XboxControllerAllDPad.svg/800px-XboxControllerAllDPad.svg.png)

[<- Back to Coding References](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/Coding-Reference)