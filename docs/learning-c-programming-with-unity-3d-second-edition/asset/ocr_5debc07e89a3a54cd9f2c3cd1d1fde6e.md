![](bbox=[0.19, 0.08, 0.4, 0.31])

+   - label is initially ignored.
+   - executes what might be after the label as normal.
+   - goto tells C# to go up to StartOver:
+   - executes what might be after the label as normal.
+   - Without an escape condition this repeats forever.

The statement `StartOver:` acts as bookmark. Initially the bookmark has no effect on how code is executed. Anything after the identified label is executed as normal. When the `goto` is reached execution jumps to the bookmark and continues executing code from that point on. There's nothing wrong with the above statemen syntactically, and it's just not very useful. The flow of execution can be controlled by other means between the label and the `goto` statement.

```
```csharp
int num = 0;

StartOver:

num++;
if (num > 3)
{
    goto Stop;
}

Debug.Log("Looping: " + num + " times.");
goto StartOver;

Stop:

Debug.Log("Stopped.");
```
```

This code runs until num has incremented to more than 3. Then the `goto Stop;` is reached and we skip over the `Debug.Log();` and `goto StartOver;` statements and continue after the `Stop:` label. The console in Unity 3D has the following output. In this case the `goto Stop;` acts as our escape from the repeating loop.