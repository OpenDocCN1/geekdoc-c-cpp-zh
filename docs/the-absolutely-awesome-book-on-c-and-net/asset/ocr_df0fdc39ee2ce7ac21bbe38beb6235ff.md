```
var list = new List<int>();
var str = "original";
PassReferenceByReference(ref list, ref str);
// list = { 2 }
// str = "modified"
```

The out keyword is used for passing parameters by reference in a slightly different way. As the meaning of the keyword implies, no value is passed into the method. Out parameters are only used to output values from the method. This means that an out parameter (either value-typed or reference-typed) must be initialized inside the method before the method exits. Even the method itself isn't allowed to read the parameter value before initializing it.

For value types, a reference to the actual value is output to the caller and overwrites any value the variable might have had.

```
void PassValueAsOut(out int number, out Point point)
{
    number += 1; // will not compile
    number = 2;
    point.X += 1; // will not compile
    point = new Point(2, 1);
}
```

```
var number = 1;
var point = new Point(1, 1);
PassValueAsOut(out number, out point);
// number = 2
// point.X = 2, point.Y = 1
```

For reference types, a reference to the reference to the actual value is output to the caller and overwrites any value the variable might have had before.

```
void PassReferenceAsOut(out List<int> list, out string str)
{
    list.Add(1); // will not compile
    list = new List<int>(new[] { 2 });
    str = "modified";
}
```