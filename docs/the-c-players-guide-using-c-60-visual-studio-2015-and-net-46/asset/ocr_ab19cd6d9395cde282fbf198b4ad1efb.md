```
Random random = null;
```

And two variables that are assigned the same reference will affect each other, because they use reference semantics:

```
Random random1 = new Random();
Random random2 = random1;
// random1 and random2 are actually referencing the same Random object now.
```

And like all reference types, this applies even as you pass the contents of a variable to a method as a parameter. If you pass an object to a method, the parameter inside the method will reference the exact same object as whatever was passed in. This means changes to the object from inside of the method will affect anything that references the same object in the method that called it, for better or worse.

```
public static void Main(string[] args)
{
    Random random = new Random();
    DoSomething(random);
}

public static void DoSomething(Random r)
{
    // The variable 'r' references the same exact object as 'random' in Main.
    // The two variables are two different references that refer to the same object.
    Console.WriteLine(r.Next());
}
```

![](bbox=[0.125, 0.492, 0.906, 0.942])