In addition, you can use modifiers to refine the declaration of a class. The list of all modifiers defined in the table are as follows:4

| Modifier | Description |
| --- | --- |
| Sealed | Class can't be inherited by a derived class |
| Static | Class contains only static members |
| Unsafe | The class that has some unsafe construct likes pointers. |
| Abstract | The instance of the class is not created if the Class is abstract. |

# Multiple Class Declaration

Sometimes circumstances need multiple classes to be declared in a single namespace. Therefore, it is not require to add a separate class to the solution. Instead, you can introduce the new class into the existing program.cs or another one as in the following:5

```
```csharp
using System;
namespace cops
{
    class Program
    {
        public void MainFunction()
        {
            Console.WriteLine("Main class");
        }
        static void Main(string[] args)
```
```