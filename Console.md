# About
Gruel's console consists of 2 main parts. 

## Console


## Obelisk

# Setup
To use the console in your project drag the Console prefab into your scene.

# Settings
The console settings can be found on a scriptable object called ConsoleConfig found in the Gruel folder: `Gruel/Console/ConsoleConfig`.

# Opening the console
By default the console uses a view called Obelisk. It can be opened by hitting the ``` ` ``` key.

![Obelisk screenshot](/images/console/console_obelisk.png)

# Accessing the console from code
The console can be accessed by either typing out it's namespace each use:
``` C#
Gruel.Console.Log("Hello");
```

Or by adding it's namespace to the top of each file.
``` C#
using Console = Gruel.Console;

private void MyFunction() {
    Console.Log("Hello");
}
```

# Logging
The console has the same log types as Unity:
* Error
* Assert
* Warning
* Log
* Exception

They can be used using the following commands:
``` C#
Console.Log("Hello");
Console.LogWarning("Hello");
Console.LogError("Hello");
Console.LogAssert("Hello");
Console.LogException("Hello");
```

Parameters can also be used to specify the LogType.
``` C#
Console.Log("This is a warning!", LogType.Warning);
```

For logs of type LogType.Log, custom colors can also be specified. The first color parameter is for the text, and the second is the background.
``` C#
Console.Log("Hello", Color.white, Color.black);
```