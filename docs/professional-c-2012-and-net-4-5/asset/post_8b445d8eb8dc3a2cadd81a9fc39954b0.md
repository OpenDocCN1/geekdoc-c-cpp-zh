
> NOTE There is a slight cheat here: in fact, when converting a uint to a float, there can be a loss in precision, but Microsoft has deemed this error sufficiently marginal to count the uint-to-float cast as implicit.

However, if you have a float that you would like to be converted to a Currency, the conversion is not guaranteed to work. A float can store negative values, which Currency instances can't, and a float can store numbers of a far higher magnitude than can be stored in the (uint) dollar field of Currency. Therefore, if a float contains an inappropriate value, converting it to a Currency could give unpredictable results. Because of this risk, the conversion from float to Currency should be defined as explicit. Here is the first attempt, which will not return quite the correct results, but it is instructive to examine why:

```csharp
public static explicit operator Currency(float value)
{
    uint dollars = (uint)value;
    ushort cents = (ushort)((value-dollars)*100);
    return new Currency(dollars, cents);
}
```

The following code will now successfully compile:

```csharp
float amount = 45.63f;
Currency amount2 = (Currency)amount;
```

However, the following code, if you tried it, would generate a compilation error, because it attempts to use an explicit cast implicitly:

```csharp
float amount = 45.63f;
Currency amount2 = amount; // wrong
```

By making the cast explicit, you warn the developer to be careful because data loss might occur. However, as you will soon see, this is not how you want your Currency struct to behave. Try writing a test harness and running the sample. Here is the Main() method, which instantiates a Currency struct and attempts a few conversions. At the start of this code, you write out the value of balance in two different ways (this will be needed to illustrate something later in the example):

```csharp
static void Main()
{
    try
    {
        Currency balance = new Currency(50,35);
        Console.WriteLine(balance);
        Console.WriteLine("Balance is * " + balance);
        Console.WriteLine("Balance is using ToString() " + balance.ToString());
        float balance2 = balance;
        Console.WriteLine("*After converting to float, = " + balance2);
        balance = (Currency)balance2;
        Console.WriteLine("*After converting back to Currency, = " + balance);
        Console.WriteLine("Now attempt to convert out of range value of " +
            "-50.50 to a Currency:");
        checked
        {
            balance = (Currency) (-50.50);
            Console.WriteLine("Result is " + balance.ToString());
        }
    }
    catch(Exception e)
    {
        Console.WriteLine("Exception occurred: " + e.Message);
    }
}
```

Notice that the entire code is placed in a try block to catch any exceptions that occur during your casts. In addition, the lines that test converting an out-of-range value to Currency are placed in a checked block in an attempt to trap negative values. Running this code produces the following output:

## SIMPLECURRENCY

```
50.35
Balance is $50.35
Balance is (using ToString()) $50.35
After converting to float = 50.35
After converting back to Currency = $50.34
Now attempt to convert out of range value of -$100.00 to a Currency:
Result is $4294967246.00
```

This output shows that the code did not quite work as expected. First, converting back from float to Currency gave a wrong result of $50.34 instead of $50.35. Second, no exception was generated when you tried to convert an obviously out-of-range value.

The first problem is caused by rounding errors. If a cast is used to convert from a float to a uint, the computer will truncate the number rather than round it. The computer stores numbers in binary rather than decimal, and the fraction 0.35 cannot be exactly represented as a binary fraction (just as 1/3 cannot be represented exactly as a decimal fraction; it comes out as 0.3333 recurring). The computer ends up storing a value very slightly lower than 0.35 that can be represented exactly in binary format. Multiply by 100 and you get a number fractionally less than 35, which is truncated to 34 cents. Clearly, in this situation, such errors caused by truncation are serious, and the way to avoid them is to ensure that some intelligent rounding is performed in numerical conversions instead.

Luckily, Microsoft has written a class that does this: System.Convert. The System.Convert object contains a large number of static methods to perform various numerical conversions, and the one that we want is Convert.ToInt16(). Note that the extra care taken by the System.Convert methods does come at a performance cost. You should use them only when necessary.

Let's examine the second problem—why the expected overflow exception wasn't thrown. The issue here is this: The place where the overflow really occurs isn't actually in the Main() routine at all—it is inside the code for the cast operator, which is called from the Main() method. The code in this method was not marked as checked.

The solution is to ensure that the cast itself is computed in a checked context too. With both this change and the fix for the first problem, the revised code for the conversion looks like the following:

```csharp
public static explicit operator Currency (float value)
{
    checked
    {
        uint dollars = (uint)value;
        ushort cents = Convert.ToInt16((value-dollars)*100);
        return new Currency(dollars, cents);
    }
}
```

Note that you use Convert.ToInt16() to calculate the cents, as described earlier, but you do not use it for calculating the dollar part of the amount. System.Convert is not needed when calculating the dollar amount because truncating the float value is what you want there.

> NOTE The System.Convert methods also carry out their own overflow checking. Hence, for the particular case we are considering, there is no need to place the call to Convert.ToUInt16() inside the checked context. The checked context is still required, however, for the explicit casting of value to dollars.

You won't see a new set of results with this new checked cast just yet because you have some more modifications to make to the SimpleCurrency example later in this section.

> NOTE If you are defining a cast that will be used very often, and for which performance is at an absolute premium, you may prefer not to do any error checking. That is also a legitimate solution, provided that the behavior of your cast and the lack of error checking are very clearly documented.

## Casts Between Classes

The Currency example involves only classes that convert to or from float—one of the predefined data types. However, it is not necessary to involve any of the simple data types. It is perfectly legitimate to define casts to convert between instances of different structs or classes that you have defined. You need to be aware of a couple of restrictions, however:

- You cannot define a cast if one of the classes is derived from the other (these types of casts already exist, as you will see).
- The cast must be defined inside the definition of either the source or the destination data type.

To illustrate these requirements, suppose that you have the class hierarchy shown in Figure 7-1.

In other words, classes C and D are indirectly derived from A. In this case, the only legitimate user-defined cast between A, B, C, or D would be to convert between classes C and D, because these classes are not derived from each other. The code to do so might look like the following (assuming that you want the casts to be explicit, which is usually the case when defining casts between user-defined classes):

```csharp
public static explicit operator D(C value)
{
    // and so on
}

public static explicit operator C(D value)
{
    // and so on
}
```

![](img/9fdff676649c44eb6299d9627f96c2c3_237_0.png)

For each of these casts, you can choose where you place the definitions—inside the class definition of C or inside the class definition of D, but not anywhere else. C# requires you to put the definition of a cast inside either the source class (or struct) or the destination class (or struct). A side effect of this is that you cannot define a cast between two classes unless you have access to edit the source code for at least one of them. This is sensible because it prevents third parties from introducing casts into your classes.

After you have defined a cast inside one of the classes, you cannot also define the same cast inside the other class. Obviously, there should be only one cast for each conversion; otherwise, the compiler would not know which one to use.

## Casts Between Base and Derived Classes

To see how these casts work, start by considering the case in which both the source and the destination are reference types, and consider two classes, MyBase and MyDerived, where MyDerived is derived directly or indirectly from MyBase.
