inside of the method will affect variables that reference the same instance in the calling method, for better or worse.

```
public static void Main(string[] args)
{
    Random random = new Random();
    DoSomething(random);
}
```

```
public static void DoSomething(Random r)
{
    // The variable 'r' references the same instance as 'random' in Main. Two references, same instance.
    Console.WriteLine(r.Next());
}
```

![](bbox=[0.15, 0.265, 0.9, 0.7])