```
Class Complex
{
    ...
    public override int GetHashCode()
    {
        return base.GetHashCode();
    }
}
```

+   6. On the Build menu, click Rebuild Solution.

Verify that the solution now builds without reporting any warnings.

+   7. Display the Program.cs file in the Code and Text Editor window. Add the following code to the end of the DoWork method:

```
static void DoWork()
{
    ...
    if (temp == first)
    {
        Console.WriteLine("Comparison: temp == first");
    }
    else
    {
        Console.WriteLine("Comparison: temp != first");
    }

    if (temp == temp)
    {
        Console.WriteLine("Comparison: temp == temp");
    }
    else
    {
        Console.WriteLine("Comparison: temp != temp");
    }
}
```

> Note The expression temp == temp generates a warning message “Comparison made to same variable; did you mean to compare to something else?” In this case, you can ignore the warning because this comparison is intentional; it is to verify that the == operator is working as expected.

+   8. On the Debug menu, click Start Without Debugging. Verify that the final two messages displayed are these:

```
Comparison: temp == first
Comparison: temp == temp
```

+   9. Close the application, and return to Visual Studio 2010.