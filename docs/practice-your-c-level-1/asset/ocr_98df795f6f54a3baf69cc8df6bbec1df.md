9. Create an array which can support 7 integers and fill it with the following values at the noted indexes:
[0] = 27
[2] = 33
[4] = 55
[6] = 11
Print the whole array out using a for loop. Observe and comment on the values printed out.

```
```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
static void Main(string[] args)
{
int[] intArray = new int[7];
intArray[0] = 27; intArray[2] = 33;
intArray[4] = 55; intArray[6] = 11;
for (int i = 0; i < intArray.Length; i++)
Console.WriteLine("intArray[{0}] = {1}", i, intArray[i]);
Console.ReadKey();
}
}
}
```
```

```
```
Output
intArray[0] = 27
intArray[1] = 0
intArray[2] = 33
intArray[3] = 0
intArray[4] = 55
intArray[5] = 0
intArray[6] = 11
```
```

Notes/Comments: Note that the array entries that were not assigned any values are reported as having a value of 0, which we never assigned them! Clearly the unassigned entries are automatically assigned the default value for their type. Contrast this answer with the solution to the exercise below using a int? array instead of the int array just used.

10. Create an array that can support 7 nullable integers and fill it with the following values in the indicated indexes:
[0] = 27
[2] = 33
[4] = 55
[6] = 11
(the same array contents as the int[] in the preceding exercise)
Print the whole array out using a for loop and observe and comment on the values therein, comparing and contrasting the values thereof with the output from the exercise above.

```
```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
static void Main(string[] args)
{
int?[] intArray = new int?[7];
intArray[0] = 27; intArray[2] = 33;
intArray[4] = 55; intArray[6] = 11;
for (int i = 0; i < intArray.Length; i++)
Console.WriteLine("intArray[{0}] = {1}", i, intArray[i]);
Console.ReadKey();
}
}
}
```
```

```
```
Output
intArray[0] = 27
intArray[1] =
intArray[2] = 33
intArray[3] =
intArray[4] = 55
intArray[5] =
```
```