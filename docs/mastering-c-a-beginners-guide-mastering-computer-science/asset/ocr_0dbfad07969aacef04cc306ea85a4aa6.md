argument. We developed a calculator class with two overloaded versions of the add function to show the runtime resolution of dynamic objects. The following is a sample of code from my calculator class.

```
class Calculator
{
public double Add ( int i, double j )
{
return i+j;
}

public double Add ( int i, int j )
{
return System.Convert.ToDouble( i+j );
}
}
```

Next, we have written the following code section in the main() method to call the add methods dynamically.

```
static void Main ( string[] args )
{
Calculator objcal = new Calculator ( );
dynamic myDynamic = GetIntValue ( );
GetDoubleValue ( );
dynamic myDynamic1 =
Console.WriteLine( objcal.Add ( myDynamic,
myDynamic1 ) );
Console.ReadLine ( );
dynamic myDynamic2 = GetIntValue ( );
dynamic myDynamic3 = GetIntValue ( );

Console.WriteLine ( objcal.Add (
myDynamic2, myDynamic3 ) );
```