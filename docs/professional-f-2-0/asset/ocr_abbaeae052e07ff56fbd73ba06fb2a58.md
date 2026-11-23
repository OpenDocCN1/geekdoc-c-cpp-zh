```
| Soda.Coke -> "Ah, so sweet!"
| Soda.DietCoke -> "Just one calorie!"
| _ -> "Bleah"
System.Console.WriteLine(message)
```

Doing this, however, is relatively dangerous, just as it is in C# or Visual Basic code, because the original value (rawInt in the preceding example) can be any acceptable 32-bit integer value, and the calculated enumerated type wouldn’t necessarily match up against the integer passed in. This makes the enumerated type “imperfect,” in that it’s possible for the enumerated type to hold a value outside the acceptable list of values for it:

![](bbox=[0.03, 0.29, 0.1, 0.38])

```
let rawInt = 20
let unknownDrink = enum<Soda>(rawInt)
let message =
    match unknownDrink with
    | Soda.Coke -> "Ah, so sweet!"
    | Soda.DietCoke -> "Just one calorie!"
    | Soda.SevenUp -> "Clear soda!"
    | _ -> "failup!" "This should never happen!"
System.Console.WriteLine(message)
```

Code snippet ComplexCompositeTypes.fs

Unfortunately for the programmer who wrote this code, what should never happen, will.

For those cases where the values want to combine in a flag-style combination of values (such as summer camp, where campers routinely learn to mix sodas together in what was then called a “suicide soda”), F# permits the use of the CLR System.Flags attribute to the type declaration and hexadecimal values for the individual cases:

```
[<System.Flags>]
type Soda =
    | SuicideSoda
    | Coke = 0x0001
    | DietCoke = 0x0002
    | SevenUp = 0x0004
    | Grenadine = 0x0008
```

This allows the F# programmer the complete freedom to create their perfect drink:

```
let perfectDrink = SuicideSoda.Coke ||| SuicideSoda.Grenadine
```

The values that make up the perfect drink can then be extracted using typical bitmask coding:

```
System.Console.WriteLine("It contains Coke? {0}",
    (if perfectDrink &&& SuicideSoda.Coke =
        SuicideSoda.Coke
    then "true" else "false"))
System.Console.WriteLine("It contains DietCoke? {0}",
    (if perfectDrink &&& SuicideSoda.DietCoke =
        SuicideSoda.DietCoke then "true" else "false"))
```

Because the enumerated types created here are .NET-compatible enumerated types, all the methods defined by System.Enum are also accessible for them, which can sometimes simplify working with them:

```
let enumNames = System.Enum.GetNames(typeof<Soda>)
let enumValues = System.Enum.GetValues(typeof<Soda>)
```