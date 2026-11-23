```
public static string GetCurrencyUnit()
{
    return "Dollar";
}

public static explicit operator Currency (float value)
{
    checked
    {
        uint dollars = (uint)value;
        ushort cents = (ushort)((value - dollars) * 100);
        return new Currency(dollars, cents);
    }
}

public static implicit operator float (Currency value)
{
    return value.Dollars + (value.Cents / 100.0f);
}

public static implicit operator Currency (uint value)
{
    return new Currency(value, 0);
}

public static implicit operator uint (Currency value)
{
    return value.Dollars;
}
}
```

Now you can use the GetAsString instance as follows:

```
private delegate string GetAsString();

static void Main()
{
    int x = 40;

    GetAsString firstStringMethod = x.ToString;
    Console.WriteLine("String is {0}", firstStringMethod());

    Currency balance = new Currency(34, 50);

    // firstStringMethod references an instance method
    firstStringMethod = balance.ToString;
    Console.WriteLine("String is {0}", firstStringMethod());

    // firstStringMethod references a static method
    firstStringMethod = new GetAsString(Currency.GetCurrencyUnit);
    Console.WriteLine("String is {0}", firstStringMethod());
}
```

This code shows how you can call a method via a delegate and subsequently reassign the delegate to refer to different methods on different instances of classes, even static methods or methods against instances of different types of class, provided that the signature of each method matches the delegate definition.