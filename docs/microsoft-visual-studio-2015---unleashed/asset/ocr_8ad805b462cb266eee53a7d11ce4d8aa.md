```
Debugger2 debugger = (Debugger2)_applicationObject.Debugger;

If (debugger.CurrentMode != dbgDebugMode.dbgRunMode)
{
    debugger.Go();
}
```