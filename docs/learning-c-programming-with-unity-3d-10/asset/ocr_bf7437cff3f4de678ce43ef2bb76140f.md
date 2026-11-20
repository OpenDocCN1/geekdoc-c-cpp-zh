The above enum might be quite contrived, but we know how many labels we need if we use this case in a switch. It should be obvious that our first case label should look like case cases.firstCase: and we should fill in the rest of the case statements in order.

switch statements are limited to a select different types of data.

```
```csharp
float f = 2.0f;
switch (f)
{
    case Debug.Log("less than 1.0f");
    break;
    case f > 3.0f:
    Debug.Log("more than 3.0f");
    break;
    default:
    Debug.Log("neither case");
    break;
}
```
```

The above might look valid, but we'll get the following error:

Assets/Test.cs(15,1) : error CS0151: A switch expression of type 'float' cannot be converted to an integral type, bool, char, string, enum or nullable type

A switch is allowed to use only "integral, bool, char, string, enum, or nullable" types of data. We have yet to cover some of these different data types, but at least we know what a data type is. We do know that we can use ints and enums. In most cases, this should be sufficient.

switch statements should be used when one and only one thing needs to happen based on a single parameter:

```
```csharp
int a = 0;
int b = 1;
switch (a)
{
    case 0:
    switch (b)
    {
        case 1:
        Debug.Log("might not be worth it");
        break;
    }
    break;
}
```
```

Having a switch statement nested in one of the cases of another switch statement isn't common. There's nothing really stopping you from being able to do this, but it's probably better to look for a more elegant solution.

```
```csharp
void Update ()
{
    int a = 0;
    switch (a)
    {
        case 0:
        FirstFunction();
        break;
        case 1:
```
```