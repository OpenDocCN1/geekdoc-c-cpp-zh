```
reader = null;
}
}
disposed = true;
}
```

The pattern follows several best practices:

+   - The disposing logic is implemented in a separate Dispose method accepting a bool parameter. The parameterless Dispose method from the IDisposable interface always calls it with the value true so that the disposing logic gets executed. The value false is reserved for calls from the finalizer which should skip the disposing of any nested disposable instances because they could have already been finalized and shouldn't be accessed any more.
+   - The additional Dispose method accepting a bool parameter should be declared as protected and virtual to prevent the calls from outside the type and to allow deriving types to override it.
+   - The parameterless Dispose method should not be virtual to prevent deriving types from modifying its logic.
+   - No other overloads of the Dispose method should be implemented, so that the methods with this name are only used for the disposing logic.
+   - The parameterless Dispose method should call the GC.SuppressFinalize method after the Dispose method has successfully completed to indicate that the finalizer doesn't need to be called (see the following chapter for details).
+   - It should be safe to call the Dispose method multiple times.
+   - The Dispose method should never throw an exception unless the process is in a corrupt state and the application should close. Calls of the Dispose method from the using statement and from the finalizer do not handle any exceptions being thrown.
+   - If an instance of the type is attempted to be used after the Dispose method has been called, the ObjectDisposedException should be thrown whenever the nested disposable instance would need to be used.