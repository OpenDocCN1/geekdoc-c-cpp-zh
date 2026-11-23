```
var builder = new StringBuilder();
foreach (string outputLine in outputLines)
    builder.AppendLine(outputLine);
}
return builder.ToString();
}
```

```
public Logger<R> Bind<R>(Func<T, Logger<R>> g) {
    var r = g(val);
    return new Logger<R>(r.Value, outputLines.Append(r.outputLines));
}
}
```

code snippet Logger.cs

There are also three helper methods for Logger:

```
public static class LoggerHelpers {
    public static Logger<T> ToLogger<T>(this T val) {
        return new Logger<T>(val);
    }

    public static Logger<T> ToLogger<T>(this T val, string message) {
        return new Logger<T>(val, message);
    }

    public static Logger<T> ToLogger<T>(this T val, string format, params object[] args) {
        return new Logger<T>(val, String.Format(format, args));
    }
}
```

Logger implementation is straightforward. Like the Maybe monad, it stores a computation value, but extends the information by adding its own management information. In the case of Logger, this is a list of output lines. Logger has the capability to construct a complete text from these output lines, which happens when logging needs to take place. Finally, the Bind method is simple: call the delegate that represents the next function in the chain. Append the resulting log output to the log output that has been accumulated up to this point, and return a new Logger instance with the return value from the chained function and the combined log output list.

Here's an example of using the Logger monad:

```
private static void Logger() {
    var orders = new List<Order>() {
        new Order{ Date = new DateTime(2010, 6, 3), Value = 29.9m},
        new Order{ Date = new DateTime(2010, 6, 3), Value = 18.6m},
        new Order{ Date = new DateTime(2010, 6, 4), Value = 119.99m},
        new Order{ Date = new DateTime(2010, 7, 1), Value = 3.99m},
        new Order{ Date = new DateTime(2010, 7, 2), Value = 47.62m},
        new Order{ Date = new DateTime(2010, 7, 3), Value = 99.99m}
    };
```

```
var average =
    orders.ToLogger("Starting with a list of {0} orders*", orders.Count()).
```