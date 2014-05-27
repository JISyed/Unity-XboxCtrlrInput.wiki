[<- Back to Coding References](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/Coding-Reference)

### Signature

```csharp
static int GetNumPluggedCtrlrs();
```

### Description

`GetNumPluggedCtrlrs()` returns the number of Xbox controllers plugged into the computer. If on Windows, XInput's record keeping is used to look for connected Xbox controllers. On other platforms, XCI counts joysticks that have "Xbox", "XBOX", or "Microsoft" in its name.

### Example 

```csharp
using UnityEngine;
using XboxCtrlrInput;

public class Example : MonoBehavior
{
    void Start()
    {
        int numOfCtrlrs = XCI.GetNumPluggedCtrlrs();
        Debug.Log("There are " + numOfCtrlrs + " Xbox controllers plugged in.");
    }
}
```

[<- Back to Coding References](https://github.com/JISyed/Unity-XboxCtrlrInput/wiki/Coding-Reference)