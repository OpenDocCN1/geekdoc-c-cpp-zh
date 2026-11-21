```
public RandomNumber()
{
    MinValue = int.MinValue;
    MaxValue = int.MaxValue;
}

// Get the next random number and
// create an entry in the event log
public int Get()
{
    Random r = new Random();
    int random = r.Next(MinValue, MaxValue);

    EventLog eventLog = new EventLog();
    eventLog.Source =
        "MathUtil.RandomNumber v1.1";
    eventLog.WriteEntry(
        "Random Number: " + random);
    return random;
}
}
```

+   3. Click Project > MathUtil Properties. On the Application tab, click the Assembly Information button.

+   4. In the Assembly Information dialog box, change the minor version of the assembly, making the Assembly version 1.1.0.0 (see Figure 4-12). A unique GUID identifies the assembly. Neutral language specifies which culture the assembly supports. The default is none meaning that the assembly is not tied to a particular geographic region.

Figure 4-12 Changing the Assembly version for the MathUtil assembly

![](bbox=[0.26, 0.53, 0.72, 0.87])

+   5. Build the MathUtil project.

+   6. Open the Visual Studio command prompt in administrative mode and change the path to the MathUtil project's output folder.