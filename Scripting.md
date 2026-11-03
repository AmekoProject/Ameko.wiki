You can use scripts and libraries to enhance your Ameko experience. This page will cover the basics of writing your own scripts and libraries for Ameko's Package Manager system.

Scripts are written in standard C#. There are also [Scriptlets](https://github.com/9vult/Ameko/wiki/Scriptlets), which are much more constrained, but may be suitable for simple automations.

##  What's in a script?

All scripts are required to have two things: a self-identifying constructor, and a default entry point. Let's begin by looking at the "self-identification" part.

### PackageInfo

`PackageInfo` contains basic information that identifies your script to Ameko:

```csharp
class PackageInfo
{
    string DisplayName;
    string QualifiedName;
    MethodInfo[] Exports; // Optional
    LogDisplay LogDisplay; // Optional
    string? Submenu; // Optional
    bool Headless; // Optional
}
```

- **Display Name** is the name users of the script will see in the Package Manager and in the scripts menu.
- **Qualified Name** is a unique namespaced identifier for the script. The most common format is `authorName.scriptName`, but this is by no means required.
- **Exports** describes the script's exported methods. We'll take a closer look at this later.
- **LogDisplay** tells Ameko under which circumstances to display the script log window. By default, it's set to `LogDisplay.OnError`, but there's also `LogDisplay.Forced` if you want it to open even on success.
- **Submenu** lets you define a submenu for the script. By default, scripts are placed in the root menu.
- **Headless** allows you to avoid having the default entry point in the menu *if* there are exported methods.

Now that we understand `PackageInfo`, let's take a look at what it takes to say "Hello, World!"

## Hello, World!

This Hello World example represents the simplest possible script:

```csharp
// SPDX-License-Identifier: MPL-2.0
using System.Threading.Tasks;
using Holo.Scripting;
using Holo.Scripting.Models;

public class HelloWorld : HoloScript
{
    private static readonly PackageInfo _info = new()
    {
        DisplayName = "Hello World",
        QualifiedName = "example.helloWorld"
    };

    public HelloWorld() : base(_info) { }

    public override async Task<ExecutionResult> ExecuteAsync(string? methodName, ScriptArgs? args = null)
    {
        Logger.LogInformation("Hello, World!");
        return ExecutionResult.Success;
    }
}
```

### Explanation

```csharp
// SPDX-License-Identifier: MPL-2.0
```

Flags this script as being licensed under the [Mozilla Public License 2.0](https://www.mozilla.org/en-US/MPL/2.0/). You are free to use whatever license you want as long as it permits Ameko and Holo to legally load and execute it. I recommend using the MPL as a good balance between permissive and copyleft.

```csharp
using System.Threading.Tasks;
using Holo.Scripting;
using Holo.Scripting.Models;
```

These import statements are required for all scripts. The `Tasks` import provides access to asynchronous execution and the `Holo.Scripting` imports are for the script data itself.

```csharp
public class HelloWorld : HoloScript
{
    private static readonly PackageInfo _info = new()
    {
        DisplayName = "Hello World",
        QualifiedName = "example.helloWorld"
    };

    public HelloWorld() : base(_info) { }
}
```

Create a class called `HelloWorld` that derives from `HoloScript`, providing the specified PackageInfo.

```csharp
public override async Task<ExecutionResult> ExecuteAsync(string? methodName, ScriptArgs? args = null)
{
    Logger.LogInformation("Hello, World!");
    return ExecutionResult.Success;
}
```

`ExecuteAsync` is the main entry point for scripts. When the user executes a script, this function is called. It returns an `ExecutionResult`, which we'll take a closer look at later. Here, we're just invoking the `Logger` to print "Hello, World!" to the log and returning success.

> [!NOTE]
> The Logger is *not* an `ILogger` from `Microsoft.Extensions.Logging`. Rather it is a [`HoloLogger`](https://github.com/AmekoProject/Ameko/blob/master/Holo/Scripting/HoloLogger.cs), a wrapper designed to help facilitate the script log window.

Next, we'll dive into the `methodName` parameter.

## Doing more than one thing

There's a good chance you want your script to do more than one thing. Maybe you want a "Do *x* on all lines" and a "Do *x* on selected lines". This is where those Exports come into play.

### MethodInfo

```csharp
class MethodInfo
{
    string DisplayName;
    string QualifiedName;
    string? Submenu; // Optional
}
```

- **Display Name** is again, the display name of the method - "Add", for example.
- **Qualified Name** is a unique identifier for the method.
- **Submenu** allows you to put the method in a submenu.

Now, let's make a calculator that can calculate whatever you want, as long as it's adding and subtracting the numbers `5` and `10`.

```csharp
// SPDX-License-Identifier: MPL-2.0
using System.Threading.Tasks;
using Holo.Scripting;
using Holo.Scripting.Models;

public class HanksCalculator : HoloScript
{
    private static readonly PackageInfo _info = new()
    {
        DisplayName = "Hank's Calculator",
        QualifiedName = "hankhill.calculator",
        Exports = [
            new MethodInfo
            {
                DisplayName = "Add",
                QualifiedName = "add"
            },
            new MethodInfo
            [
                DisplayName = "Subtract",
                QualifiedName = "subtract"
            ]
        ],
        Headless = true
    };

    public HanksCalculator : base(_info) { }

    public override async Task<ExecutionResult> ExecuteAsync(string? methodName, ScriptArgs? args = null)
    {
        if (string.IsNullOrEmpty(methodName)) // Null check!
            return ExecutionResult.Failure;
        switch (methodName)
        {
            case "add":
                Logger.LogInformation(5 + 10);
                break;
            case "subtract":
                Logger.LogInformation(5 - 10);
                break;
            default:
                Logger.LogError($"Unknown method {methodName}");
                break;
        }
        return ExecutionResult.Success;
    }
}
```

### Explanation

Well, there's a bit more to see here! You'll notice that we've set `Headless = true`. This will prevent the "root" entry point (with no method name) from being listed in the scripts menu. (We're only allowed to use it because we have exported methods.)

Now, onto the main event:

```csharp
public override async Task<ExecutionResult> ExecuteAsync(string? methodName, ScriptArgs? args = null)
```

If the user invokes an exported method, Ameko will call this method with the provided function name. Otherwise, the parameter will be `null`. You should always perform a null check if you're planning on exporting methods. Additionally, the null check can be used to perform the "root action" if Headless is false.

What you do with this info is up to you. A common paradigm is to use a `switch` block, as seen in the example:

```csharp
switch (methodName)
{
    case "add":
        Logger.LogInformation(5 + 10);
        break;
    case "subtract":
        Logger.LogInformation(5 - 10);
        break;
    default:
        Logger.LogError($"Unknown method {methodName}");
        break;
}
```

The `switch` block executes the section with the appropriate label, or `default` if none of them match. Because this is a simple example, all options are self-contained, but for larger scripts, you'll probably want to split the options out into their own functions:

```csharp
// In the execute method
switch (methodName)
{
    case "add":
        Add();
        break;
}

// Outside the method, in the class
private void Add() { ... }
```

Now we know the basics of setting up a script, so let's actually do something useful!

## Interacting with Ameko

It's time to get to the things you actually want to do! Let's make a script that modifies the currently-selected event.

### The ScriptServiceLocator

The `ScriptServiceLocator` is what Ameko uses to expose internal functionality to scripts. For example, to get the currently-open `Workspace` (which contains the ASS Document), you need access to the open `Project`, which is provided by the `ProjectProvider`. Sounds complicated, right? Fortunately, while there is a bit of boilerplate involved, the actual process is quite simple!

The `ScriptServiceLocator` is accessible from anywhere, but it's best to use it either in your script's constructor or as part of the variable definition:

```csharp
// The Locator and Project Provider are in this import:
using Holo.Providers;

// You can use the locator here at definition-time
private readonly IProjectProvider projectProvider;

// Or you can use it in the constructor
public MyCoolScript() : base(_info)
{
    projectProvider = ScriptServiceLocator.Get<IProjectProvider>();
}
```

And that's it! You now have access to the `ProjectProvider`. You may be wondering why we asked for an `IProjectProvider`, and that's because Ameko uses Dependency Injection under the hood. The only part relevant to scripting is that you'll need to request an interface, hence the `I`.

Currently, the following services are available via the locator:

- [`IProjectProvider`](https://github.com/AmekoProject/Ameko/blob/master/Holo/Providers/IProjectProvider.cs) - Provides access to the current project.
- [`IConfiguration`](https://github.com/AmekoProject/Ameko/blob/master/Holo/Configuration/IConfiguration.cs) - The user's configuration.
- [`IGlobals`](https://github.com/AmekoProject/Ameko/blob/master/Holo/Configuration/IGlobals.cs) - Global values, e.g. styles, colors, etc.
- [`IScriptConfigurationService`](https://github.com/AmekoProject/Ameko/blob/master/Holo/Scripting/IScriptConfigurationService.cs) - Configuration for your script.
- [`IMessageService`](https://github.com/AmekoProject/Ameko/blob/master/Holo/Providers/IMessageService.cs) - Display a message in the bottom left of the window.
- [`IMessageBoxService`](https://github.com/AmekoProject/Ameko/blob/master/Holo/Providers/IMessageBoxService.cs) - Display Message & Input boxes.
- [`IWindowService`](https://github.com/AmekoProject/Ameko/blob/master/Holo/Providers/IWindowService.cs) - Display Windows & Dialogs.
- [`ICultureService`](https://github.com/AmekoProject/Ameko/blob/master/Holo/Providers/ICultureService.cs) - User's language.
- [`IScriptInvoker`](https://github.com/AmekoProject/Ameko/blob/master/Holo/Providers/IScriptInvoker.cs) - Invoke other scripts.

### The Script Invoker

You may have noticed the `ScriptArgs? args = null` in the `ExecuteAsync` definition. Ameko allows scripts to invoke other scripts! But, while it makes sense to prompt the user for input with a GUI when the user executes the script themselves, it might not make sense when the script is being invoked by another script. That's where `ScriptArgs` comes in. When invoking another script, you can pass arguments to it, and the invoked script can use them to its heart's content.

Here's how it works:

1. Script A pulls in the ScriptInvoker: `var invoker = ScriptServiceLocater.Get<IScriptInvoker>();`
2. Script A defines the arguments: `var args = new ScriptArgs().With("name": "Joe").With("times", 5);`
3. Script A invokes Script B: `var result = await invoker.InvokeAsync("example.scriptB", args);`
4. Script B receives the arguments: `if (args.TryGet<string>("name", out var name)) { ... }`

### Let's build a script that does something!

Finally, a script that does something! This script will naïvely make the the text content of the selected event UPPERCASE (without regard for tags).

```csharp
// SPDX-License-Identifier: MPL-2.0
using System.Threading.Tasks;
using Holo.Providers;
using Holo.Scripting;
using Holo.Scripting.Models;

public class UppercaseMachine : HoloScript
{
    private static readonly PackageInfo _info = new()
    {
        DisplayName = "Uppercase Machine",
        QualifiedName = "example.uppercaseMachine"
    };

    private readonly IProjectProvider _prjProvider = ScriptServiceLocator.Get<IProjectProvider>();

    public UppercaseMachine() : base(_info) { }

    public override async Task<ExecutionResult> ExecuteAsync(string? methodName, ScriptArgs? args = null)
    {
        var currentWorkspace = _prjProvider.Current.WorkingSpace;
        var activeEvent = currentWorkspace?.SelectionManager.ActiveEvent;

        if (activeEvent is null)
            return new ExecutionResult
            {
                Status = ExecutionStatus.Failure,
                Message = "No event selected!"
            };

        activeEvent.Text = activeEvent.Text.ToUpper();
        return ExecutionResult.Success;
    }
}
```

### Explanation

Starting from the top, remember your imports!

```csharp
private readonly IProjectProvider _prjProvider = ScriptServiceLocator.Get<IProjectProvider>();
```

This creates a variable for our Project Provider that we can use elsewhere in our script.

```csharp
public UppercaseMachine() : base(_info) { }
```

Here we have an empty constructor. We could initialize the Project Provider here instead if we wanted to.

```csharp
var currentWorkspace = _prjProvider.Current.WorkingSpace;
```

First step in getting access to the selected ("active") event: Getting the current workspace, or WorkingSpace. The WorkingSpace can be null (if there's no file open), which is why the next line has a question mark - the "[conditional access operator](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators#null-conditional-operators--and-)".

```csharp
var activeEvent = currentWorkspace?.SelectionManager.ActiveEvent;
```

Finally, we have the active event! Or do we? Just as the WorkingSpace might be null, the ActiveEvent might be null. Let's make sure we actually have an event before proceeding, less we throw a `NullReferenceException` (no bueno!)

```csharp
if (activeEvent is null)
    return new ExecutionResult
    {
        Status = ExecutionStatus.Failure,
        Message = "No event selected!"
    };
```

Here we check if the active event is null, and if it is, we end the execution, returning a failing result. If your `LogDisplay` is set to `LogDisplay.OnError`, the script log window will open.

Now that we know we have an event to work with, we can UPPERCASE its text:

```csharp
activeEvent.Text = activeEvent.Text.ToUpper();
```

And that's it! That event's text is now uppercase. Unfortunately for the user, however, they have no way of undoing that...

## Commiting your changes

Ameko is constantly committing changes made by the user to history. This is why you're able to undo and redo things. However, Ameko has no way to commit changes made by scripts automatically - you must do it yourself. Fortunately, there's not that much you need to do!

Let's consider the previous example:

```csharp
activeEvent.Text = activeEvent.Text.ToUpper();
```

Here, we set the text property of the currently-selected line to be UPPERCASE.
Once we've made the change, we need to commit it to history. We edited the text of the active event, so that's exactly what we commit:

```csharp
currentWorkspace.Commit(activeEvent, ChangeType.ModifyEventText);
```

Easy peasy. If we were editing *multiple* events, we'd pass a list in:

```csharp
currentWorkspace.Commit(listOfChangedEvents, ChangeType.ModifyEventText);
```

And of course, if we were doing something else, we'd pick the appropriate `ChangeType` - like `AddEvent` or `RemoveStyle`.

## Using libraries

Using libraries is relatively straightforward:

Libraries can be imported from the Package Manager using the `//css_include` directive, which takes in the filename of the library you want to import. The directive should be placed before your script's class begins. For example, here we import a library with the qualified name `mario.shapes`. Package Manager libraries are saved to the path `qualifiedName.lib.cs`, so we will specify `mario.shapes.lib.cs`.

```csharp
using Holo;

//css_include mario.shapes.lib.cs

public class MyCoolScript : HoloScript
```

When publishing scripts that use Package Manager libraries, remember to list your dependencies!

## GUIs

Eventually, you're going to want to display some stuff to the user. Maybe have some buttons or a MessageBox or whatnot. Because scripts are hosted by Ameko (rather than Holo), you get full access to Avalonia! 

There's a lot of great examples of using Avalonia without AXAML [on Stevens Miller's examples repo](https://github.com/stevensrmiller/AvaloniaWithoutXAML/), but we'll take a quick look at a couple simple ones here.

### The button window

I'm going to stop showing the full source here, instead showing just the important parts.

```csharp
using Avalonia.Controls;
using Avalonia.Interactivity;
using Avalonia.Layout;
using Holo.Providers;

// Inside your script class
private readonly IWindowService _windowService = ScriptServiceLocator.Get<IWindowService>();

public override async Task<ExecutionResult> ExecuteAsync(string? methodName, ScriptArgs? args = null)
{
    var count = 0;

    var win = new Window { Title = "Button Window" };

    var label = new Label { Content = "Click the button to begin", };

    var button = new Button
    {
        Content = "Click me!",
        FontSize = 24,
        HorizontalAlignment = HorizontalAlignment.Center,
    };

    button.Click += (_, _) =>
    {
        count++;
        label.Content = $"Button clicks so far: {count}";
    };

    var stack = new StackPanel();
    stack.Children.AddRange([label, button]);
    win.Content = stack;

    await _windowService.ShowDialogAsync(win); // Show the window as a dialog window

    return ExecutionResult.Success;
}
```

### Explanation

The imports should be rather self-explanatory.

First, we initialize a new Avalonia window, label, and button with the given parameters. Then, we add a callback to the button's `Click` event:

```csharp
button.Click += (_, _) =>
{
    count++;
    label.Content = $"Button clicks so far: {count}";
};
```

This is an anonymous callback function. If we were doing something more complex, we might want to split it out into a full standalone function:

```csharp
button.Click += ClickCallback;

// Elsewhere
private void ClickCallback(object? sender, RoutedEventArgs e) { ... }
```

Of course, if you do that, you'll need to make `count` a global variable not scoped to the execution. So there's benefits and tradeoffs.

```csharp
var stack = new StackPanel();
stack.Children.AddRange([label, button]);
win.Content = stack;
```

Here we create a [StackPanel](https://docs.avaloniaui.net/docs/reference/controls/stackpanel), add the label and button to it, and make the panel the window's content. Windows can only have 1 child, so we need a multi-child capable panel, like the StackPanel, to contain our things.

```csharp
await _windowService.ShowDialogAsync(win);
```

Finally, we show the window as a dialog. You can also use `ShowWindow()` to show a non-dialog window, and `ShowDialogAsync<T>()` if your dialog will return an object on close.

By Default, the WindowService's `ShowX()` methods will apply automatic sizing and disable resize, but you can override this behavior by specifying width, height, or CanResize values when calling.

You'll likely want to take a look at the [Controls Reference](https://docs.avaloniaui.net/docs/reference/controls/) to see exactly what you can put in your windows.

### Message Box

Now, let's show a MessageBox to the user!

```csharp
using Holo.Models;
using Holo.Providers;
// using Material.Icons; // ← If you need a non-Info box

private readonly IMessageBoxService _msgBoxSvc = ScriptServiceLocator.Get<IMessageBoxService>();

// In ExecuteAsync
var userInput = string.Empty;

var inputBox = new TextBox { Watermark = "Input some text here!" };

button.Click += async (_, _) =>
{
    userInput = inputBox.Text;
    _ = await _msgBoxSvc.ShowAsync("Box Title", userInput);
};
```

#### Explanation

We've replaced the label with a TextBox! Then, when we click the button, we save the text from the TextBox and use it to build a MessageBox. Note that the callback is now `async`.

In this example, we're throwing away the MessageBox's result:

```csharp
_ = await _msgBoxSvc.ShowAsync(...);
```

If we were using multiple buttons, say `MsgBoxButtonSet.OkCancel`, we would want to get that result and act upon it:

```csharp
var result = await _msgBoxSvc.ShowAsync("Title", "Body", MsgBoxButtonSet.OkCancel, MsgBoxButton.Ok);

switch (result) { ... }
```

Or something along those lines.

You can also create InputBoxes:

```csharp
var result = await _msgBoxSvc.ShowInputAsync("Test", "What's your name?", string.Empty, MsgBoxButtonSet.Ok, MsgBoxButton.Ok);

if (result is null) return; // or make some default values

var (button, userInput) = result; // Get the clicked button and the text the user inputted
```

## Working with Blocks and Tags

### Blocks

For some scripts, you will want to work with the parsed event text, rather than just the text as a whole. That's where Blocks and Tags come in. Event text is made up of one or more blocks: `PlainBlock`, `OverrideBlock`, `CommentBlock`, and `DrawingBlock`. Most of the time you will be dealing with Plain and Override blocks. Let's take a look at an event:

```
{\fscx120\pos(90,140)}The quick {\i1}brown{\i0} fox{it could be an arctic fox} jumps over the lazy dog.
```

This event has 8 blocks:

1. `{\fscx120\pos(90,140)}` - Override
2. `The quick ` - Plain
3. `{\i1}` - Override
4. `brown` - Plain
5. `{\i0}` - Override
6. ` fox` - Plain
7. `{it could be an arctic fox}` - Comment
8. ` jumps over the lazy dog.` - Plain

Use `Event.ParseBlocks()` to get a read-only list of blocks. You can convert the read-only list to a mutable list to make in-place modifications: `Event.ParseBlocks().ToList()`, but `Event.SetBlocks(blocks)` is required to reflect changes in the event.

```csharp
var blocks = evt.ParseBlocks().ToList();
blocks.Add(new PlainBlock("Hello!");
evt.SetBlocks(blocks);
```

Base Block type:

```csharp
public abstract class Block
{
    public BlockType Type { get; }
    public virtual string Text { get; set; }
}
```

All blocks feature `Type` and `Text` fields. `CommentBlock` sports an additional `InnerText` field, which excludes the wrapping `{ }`, and `OverrideBlock` features `Tags` and `SetTags`.

```csharp
public class OverrideBlock
{
    public List<OverrideTag> Tags { get; }
    public void SetTags(IEnumerable<OverrideTag> tags) {}
}
```

Note that `Tags` is a mutable list, so you can use `block.Tags.Add(block)`, `block.Tags.Clear()`, etc. To replace the list as a whole, use `SetTags`:

```csharp
// Remove Pos and Org tags from the block
block.SetTags(
  block.Tags.Where(t => t is not OverrideTag.Pos or OverrideTag.Org)
);
```

If you want to access a block's tags, you will need to cast it to `OverrideBlock`. Here are some casting methods:

```csharp
// Unsafe options - make sure it is in fact an OverrideBlock first!
var over = block as OverrideBlock;
var over = (OverrideBlock)block;
// Safe options
if (block is OverrideBlock over) { ... }
var overs = blocks.OfType<OverrideBlock().ToList();
```

And now, tag time.

### Tags

All tags have an associated class, which makes working with them quite explicit (and hopefully less prone to error).

All tags have a `Name`, so you can filter by name or by type before digging in deeper. Filtering by type is recommended to avoid including "broken" tags in your search. For example, `\pos(1)` is *not* an `OverrideTag.Pos`, but an `OverrideTag.Unknown`, since it doesn't have enough arguments. This would cause a cast to fail, so it's always safer to work with types.

```csharp
var pos = Tags.OfType<OverrideTag.Pos>().FirstOrDefault(); // Null if nonexistent
```

Most tags have two ways of working with them - typed and untyped ("raw"):

```csharp
public class Pos : OverrideTag
{
    public double X;
    public double Y;
    public string? RawX;
    public string? RawY;

    public Pos(double x, double y) {}
    public Pos(string x, string y) {}
}
```

The "raw" values are the source of truth - they are what will be used when converting back to a string. The typed values will convert to and from the string following ass parsing guidelines. For example, if `RawX` is `123.45.6`, `X` will be `123.45`. If `RawY` is `asdf`, `Y` will be `0`.

This allows for a balance between the safety of "guaranteed good values" (`X`, `Y`) and the flexibility of untyped values (`RawX`, `RawY`).

When should you use which? Generally, if you're working with "end-user" values - that is, what will be shipped to the renderer - you should use the typed values. Using the typed values guarantees you will have valid values, and grants all the benefits of using ints, doubles, etc. If you're working with more behind-the-scenes stuff, like templates, you should use the raw values. After all, `!foo($bar)!` is not a number.

### Helper methods

Some helper methods have been provided (`using AssCS.Overrides.Blocks.BlockListExtensions;`):

- `int NormalizeIndex(int originIndex)`
- `int NormalizeIndex(int plainBlockIdx, int originIndex)`
- `int BlockIndexAt(int originIndex)`
- `Block GetBlockAt(int originIndex)`
- `OverrideTag? FindTag(int blockIdx, string tagName, string alt = "")`
- `int SetTag(OverrideTag tag, int normPos, int originPos)`

You may find these useful, or you may prefer to write your own helpers.

### Inserting an `OverrideBlock` into a `PlainBlock`

While the *easiest* way to do this is to work with the text directly, using blocks is the safer option. The two-parameter `NormalizeIndex` helper is useful here:

```csharp
var plainBlockIdx = 2;
var plainBlock = blocks[plainBlockIdx];
var overrideBlock = ...;

// Split the plain block
var splitIdx = NormalizeIndex(blocks, plainBlockIdx, caretPosition); // Wherever you want to split
var leftText = plainBlock.Text[..splitIdx];
var rightText = plainBlock.Text[splitIdx..];

var rightBlock = new PlainBlock(rightText);

// Update the plain block and add the new blocks after it
plainBlock.Text = leftText;
blocks.InsertRange(plainBlockIdx, [overrideBlock, rightBlock]);
```

### Updating the event's text to use new blocks

When you're done modifying blocks and tags, you will want to update the event's text. To do this, simply call `Event.SetBlocks(blocks)` and the event will be updated. Don't forget to commit your changes afterwards!

## Helping the User

You'll probably want to give the user some guidance on how to use your script. You can include a markdown file in your package declaration, and it'll be included in the Scripts tab of Ameko's Help window:

```json
{
  "QualifiedName": "9volt.generateChapters",
  "Url": "https://dc.ameko.moe/scripts/9volt/9volt.generateChapters.cs",
  "HelpUrl": "https://dc.ameko.moe/scripts/9volt/help/9volt.generateChapters.md"
}
```

You can even open the help window to your script's help page (by including a menu option, for example):

```csharp
var windowService = ScriptServiceLocator.Get<IWindowService>();
windowService.ShowHelpWindow(_info.QualifiedName);
```

## Conditional Compilation

Sometimes you may want to change the behavior of your script depending on the version of Ameko being used. This is mostly intended for scenarios where things are added and removed from the API:

```csharp
Foo();
// $IF HOLO_API_VERSION >= 1.2.0
Bar();
// $ENDIF
// $IF HOLO_API_VERSION >= 1.5.0 AND HOLO_API_VERSION < 1.7.0
Baz();
// $ENDIF
```

Here, `HOLO_API_VERSION` is guaranteed to be equivalent to the Ameko version.

The syntax requires each statement to be on its own line, and supports `>`, `<`, `>=`, `<=`, `==`, and `!=` operators, as well as `AND`. **There is no support for `OR` or `$ELSEIF`**. Versions must be full major.minor.patch triplets, e.g. `1.2.5`.

If you're wondering how this works, a preprocessor runs on the script before compilation, evaluating the statements and turning them into valid C# compiler directives. For example, given version `1.4.1`, the above example turns into:

```csharp
Foo();
#if true
Bar();
#endif
#if false
Baz();
#endif
```

Everything inside the `#if true` block is compiled, and everything inside the `#if false` one is not, allowing your script to work across breaking API changes.

## To Be Continued...

That's all I have for now! Come back later and there might be new goodies to read about! Or maybe the whole page will be different - anything's possible!
