Libraries can be used to extract common functionality for use by multiple [Scripts](https://github.com/AmekoProject/Ameko/wiki/Scripting). Libraries are written in standard C#, and cannot be used by [Scriptlets](https://github.com/9vult/Ameko/wiki/Scriptlets).

## What's in a Library?

Turns out, not much.

```csharp
public class Calculator
{
    public static int Add(int a, int b)
    {
        return a + b;
    }
}
```

Scripts can then include the library and call its methods. Libraries are saved to `[qualified-name].lib.cs`, and scripts include libraries using the `css_include` directive:

```csharp
//css_include calculator.lib.cs

// Somewhere in the script
var result = Calculator.Add(34, 35);
```

Technically, libraries don't even need a class—this is completely valid:

```csharp
public static int Add(int a, int b)
{
    return a + b;
}
```

but having an enclosing class is **strongly** recommended for encapsulation purposes.

## State

State is per-script, per-reload. Consider the following counting library:

```csharp
public class Counter
{
    private static int _count = 0;
    public static int GetCount()
    {
        return _count++;
    }
}
```

If the library is imported by both Script1 and Script2, they will have independent counts. If the user reloads the scripts, the counts reset.

## Logging

Logging can help keep users informed on the status of your library. The best way to log is to have consuming scripts pass in its `HoloLogger` instance. This allows your library's logs to be displayed in the script logging window. Here's an example:

```csharp
using Holo.Scripting;

public class Calculator
{
    private static HoloLogger? Logger = null;

    public static int Add(int a, int b)
    {
        Logger?.LogInformation("Add was called!");
        return a + b;
    }
}
```

Then, the script can provide its logger:

```csharp
public ExampleScript() : base(_info)
{
    Calculator.Logger = Logger; // Logger here is provided by the HoloScript superclass
}
```

---

That's about it for library specifics! You can explore the rest of the Holo API on the [Scripts wiki page](https://github.com/AmekoProject/Ameko/wiki/Scripting).
