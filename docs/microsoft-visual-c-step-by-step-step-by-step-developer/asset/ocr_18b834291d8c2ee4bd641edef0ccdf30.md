```
this.Real = real;
this.Imaginary = 0;
}
}
...
```

+   3. Add the following implicit conversion operator shown in bold to the Complex struct:

```
struct Complex
{
    ...
    public static implicit operator Complex(int from) => new Complex(from);
    ...
}
```

This operator converts from an int to a Complex object by returning a new instance of the Complex struct built using the constructor you created in the previous step.

+   4. Add the following explicit conversion operator shown in bold to the Complex struct:

```
struct Complex
{
    ...
    public static explicit operator int(Complex from) => from.Real;
    ...
}
```

This operator takes a Complex object and returns the value of the Real property. This conversion discards the imaginary element of the complex number.

+   5. Display the Program.cs file in the Code and Text Editor window. Then add the following code shown in bold to the end of the doWork method:

```
static void doWork()
{
    ...
    Console.WriteLine("Current value of temp is {temp}");
    if (temp == 2)
    {
        Console.WriteLine("Comparison after conversion: temp == 2");
    }
    else
    {
        Console.WriteLine("Comparison after conversion: temp != 2");
    }
    temp += 2;
    Console.WriteLine("Value after adding 2: temp = {temp}");
}
```

These statements test the implicit operator that converts an int to a Complex object. The if statement compares a Complex object to an int. The compiler generates code that converts the int into a Complex object first and then invokes the == operator of the Complex struct. The statement that adds 2 to the temp variable converts the int value 2 into a Complex object and then uses the + operator of the Complex struct.