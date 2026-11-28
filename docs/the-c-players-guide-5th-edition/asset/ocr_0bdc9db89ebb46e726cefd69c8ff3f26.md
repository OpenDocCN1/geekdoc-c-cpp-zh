Methods assume parameters are initialized when the method is called. You must initialize any variable that you pass by reference before calling it. The code below is a compiler error because y is not initialized:

```
int y;
DisplayNumber(ref y); // COMPILER ERROR!
```

# Output Parameters

Output parameters are a special flavor of ref parameters. They are also passed by reference, but they are not required to be initialized in advance, and the method must initialize an output parameter before returning. Output parameters are made with the out keyword:

```
void SetupNumber(bool useBigNumber, out double value)
{
    value = useBigNumber ? 1000000 : 1;
}
```

Which is called like this:

```
double x;
SetupNumber(true, out x);
double y;
SetupNumber(false, out y);
```

Mechanically, output parameters work the same as reference parameters. But as you can see, neither x nor y was initialized beforehand. This code expects SetupNumber to initialize those variables instead.

Output parameters are sometimes used to return more than one value from a method. You will find plenty of code that does this, but also consider returning a tuple or record since these sometimes create simpler code.

When invoking a method with an output parameter, you can also declare a variable right there, instead of needing to declare it on a previous line:

```
SetupNumber(true, out double x);
SetupNumber(false, out double y);
```

You will also encounter scenarios where the method you're calling has an output parameter that you don't care to use. Instead of a throwaway variable like junk1 or unused2, you can use a discard to ignore it:

```
SetupNumber(true, out _);
```

One notable usage of output parameters appears when parsing text. As we saw in Level 6, most built-in types have a Parse method: int x = int.Parse("3");. If these methods are called with bad data, they crash the program. These types also have a TryParse method, whose return value tells you if it was able to parse the data and supplies the parsed number as an output parameter:

```
string input = Console.ReadLine();
if (int.TryParse(input, out int value))
    Console.WriteLine($"You entered {value}.");
else
    Console.WriteLine("That is not a number!");
```