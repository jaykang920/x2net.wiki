## Capturing Log Messages

Communication links and other internal classes of x2clr can emit their own log messages. However, in order to eliminate unnecessary dependency and to utilize prevailing better logging modules (including your own), x2clr does not support out-of-box log file writing.

To capture internal log messages, you can simply register your own log message handler delegate.

```csharp
    public static int Main(string[] args)
    {
        x2.Log.Handler = (level, message) => Console.WriteLine(message);

        ...
    }
```

As shown in the example below, you can specify the minimum level of log messages that are passed into the log handler, assigning the `x2.Config.LogLevel` property with one of the `x2.LogLevel` enum constants. By default, messages of `LogLevel.Info` or higher levels are emitted.

```csharp
    x2.Config.LogLevel = x2.LogLevel.Debug;
    x2.Log.Handler = ...
```