
```
pDoubles[0] = 3.0; // pDoubles[0] is the same as *pDoubles
pDoubles[1] = 9.4; // pDoubles[1] is the same as *(pDoubles+1)
```

**NOTE** This idea of applying array syntax to pointers is not new. It has been a fundamental part of both the C and the C++ languages ever since those languages were invented. Indeed, C++ developers will recognize the stack-based arrays they can obtain using `stackalloc` as being essentially identical to classic stack-based C and C++ arrays. This syntax and the way it links pointers and arrays is one reason why the C language became popular in the 1970s, and the main reason why the use of pointers became such a popular programming technique in C and C++.

Although your high-performance array can be accessed in the same way as a normal C# array, a word of caution is in order. The following code in C# raises an exception:

```
double[] myDoubleArray = new double[20];
myDoubleArray[50] = 3.0;
```

The exception occurs because you are trying to access an array using an index that is out of bounds; the index is 50, whereas the maximum allowed value is 19. However, if you declare the equivalent array using `stackalloc`, there is no object wrapped around the array that can perform bounds checking. Hence, the following code does not raise an exception:

```
double* pDoubles = stackalloc double[20];
pDoubles[50] = 3.0;
```

In this code, you allocate enough memory to hold 20 doubles. Then you set `sizeof(double)` memory locations, starting at the location given by the start of this memory + `50 * sizeof(double)` to hold the double value 3.0. Unfortunately, that memory location is way outside the area of memory that you have allocated for the doubles. There is no knowing what data might be stored at that address. At best, you might have used some currently unused memory, but it is equally possible that you might have just overwritten some locations in the stack that were being used to store other variables or even the return address from the method currently being executed. Again, you see that the high performance to be gained from pointers comes at a cost; you need to be certain you know what you are doing, or you will get some very strange run-time bugs.

## QuickArray Example

The discussion of pointers ends with a `stackalloc` example called QuickArray. In this example, the program simply asks users how many elements they want to be allocated for an array. The code then uses `stackalloc` to allocate an array of longs that size. The elements of this array are populated with the squares of the integers starting with 0, and the results are displayed on the console (code file `QuickArray/Program.cs`):

```
class Program
{
    unsafe static void Main()
    {
        Console.Write("How big an array do you want? \n> ");
        string userInput = Console.ReadLine();
        uint size = uint.Parse(userInput);
        long* pArray = stackalloc long((int) size);
        for (int i = 0; i < size; i++)
        {
            pArray[i] = i*i;
        }
        for (int i = 0; i < size; i++)
        {
            Console.WriteLine($"Element [{i}] = {*(pArray + i)}");
        }
        Console.ReadLine();
    }
}
```

Here is the output from the QuickArray example:

How big an array do you want?
> 15
Element 0 = 0
Element 1 = 1
Element 2 = 4
Element 3 = 9
Element 4 = 16
Element 5 = 25
Element 6 = 36
Element 7 = 49
Element 8 = 64
Element 9 = 81
Element 10 = 100
Element 11 = 121
Element 12 = 144
Element 13 = 169
Element 14 = 196

## REFERENCE SEMANTICS

Chapter 3, “Objects and Types,” shows the ref keyword in action when passing arguments to methods. When passing a struct by value, the contents of the struct is copied. Passing a struct by reference (using the ref keyword, the new variable references the same data.

Using C# 7.0, you also can use the ref keyword as a modifier of the return type, and as a modifier with local variables. With C# 7.2, the readonly modifier can be added to the ref keyword to not allow changes. C# 7.2 also adds the in keyword for passing value types by reference without allowing them to change. These new features are discussed in this section.

On one hand, it’s preferable to have immutable types, as these types allow access from multiple threads without the need for synchronization, as no thread can change a value. However, immutable types also mean that a lot of data needs to be copied. With value types, data need to be copied, which, of course, also costs performance. Using references, different variables are needed to reference the same data on the heap, and probably this data also needs a copy. For example, the string type is immutable. Methods of the string type such as ToUpper and ToLower never change the string, but instead return a new string. Such objects need to be garbage collected when they are no longer referenced. You’ve seen the functionality of the garbage collector earlier in this chapter in the “Garbage Collection” section. To avoid excessive use of the garbage collector and to copy data without needing to use IntPtr and unsafe code, the enhanced functionality of the ref keyword is of immense help.

The ReferenceSemantics example makes use of these namespaces:

```
System
System.Linq
```

Have a look at the following Data class. This class contains the value type int with the variable name _anumber that is initialized in the constructor. The method Show writes the current value of the number to the console. The most interesting part is the GetNumber method. Within the implementation,

the variable _anumber is returned using the ref keyword to return a reference to it. This is made possible by the declaration of the return type of GetNumber; it is declared of type ref int to return a reference to an int. The method GetReadonlyNumber is a method that returns a ref readonly int. ref readonly is new with C# 7.2 to return a value type by reference, but not to allow it to change by the caller (code file ReferenceSemantics/Data.cs):

```
public class Data
{
    public Data(int anumber) => _anumber = anumber;
    private int _anumber;

    public ref int GetNumber() => ref _anumber;

    public ref readonly int GetReadonlyNumber() => ref _anumber;

    public void Show() => Console.WriteLine($"*Data: {_anumber}*");
}
```

Let's use the Data class and invoke the GetNumber method. The method is declared to return ref int. However, in the following code snippet, the result is written to an int. n is a local variable that keeps an int, and the result from GetNumber is copied to this variable. When you change the value of the local variable, the data from within the Data class is not changed (code file ReferenceSemantics/Program.cs):

```
static void UseMember()
{
    Console.WriteLine(nameof(UseMember));
    var d = new Data(11);
    int n = d.GetNumber();
    n = 42;
    d.Show();
    Console.WriteLine();
}
```

When you run the application, the output shows that the Data class still contains the initialized data after the change of the local variable:

UseMember Data: 11

Making a small change to the implementation in the method UseRefMember, the GetNumber method is invoked to return a ref specifying the ref keyword before the method, and the variable n to be a ref local, and thus it directly references _anumber within the Data class. A local variable can also be declared with the ref readonly modifier. The result of the method GetNumber returning a ref can be assigned to a ref readonly int. This guarantees that the variable n2 cannot be changed. The compiler complains if n2 would be changed (code file ReferenceSemantics/Program.cs):

```
static void UseRefMember()
{
    Console.WriteLine(nameof(UseRefMember));
    var d = new Data(11);
    ref int n = ref d.GetNumber();
    n = 42;
    d.Show();

    ref readonly int n2 = d.GetNumber();
    // n2 = 42; // not allowed - it's readonly!
    Console.WriteLine();
}
```

When you run the application with this change, the data within the Data class is changed. Fast direct access is possible without needing to use IntPtr and unsafe code:

```
UseRefMember
Data: 42
```

Next, let's invoke the method GetReadonlyNumber. This method returns ref readonly int. You can assign the result to an int. Assigning a ref to an int makes a copy. The copy can be changed, but doesn't change the original. Assigning the result to a ref readonly int passes the result by reference, but the result cannot be changed (code file ReferenceSemantics/Program.cs):

```
static void UseReadonlyRefMember()
{
    Console.WriteLine(nameof(UseReadonlyRefMember));
    var d = new Data(11);
    int n1 = d.GetReadonlyNumber(); // create a copy
    n1 = 42;
    d.Show();
    // ref int n = d.GetReadonlyNumber(); // not allowed
    // ref readonly int n2 = d.GetReadonlyNumber();
    // n2 = 42; // not allowed
    Console.WriteLine();
}
```

The result of this method is an unchanged Data member:

```
UseReadonlyRefMember
Data: 11
```

## Passing ref and returning ref

Let's get into another example: passing a ref int and returning a ref int. The Max method receives x and y parameters by ref, and returns the higher of these two values by ref (code file ReferenceSemantics/Program.cs):

```
static ref int Max(ref int x, ref int y)
{
    if (x > y) return ref x;
    else return ref y;
}
```

Without needing to make copies of the variables x and y, passing them to the method Max gives a fast way to return the higher value. This can be really useful if this method is invoked often:

```
static void UseMax()
{
    Console.WriteLine(nameof(UseMax));
    int x = 4, y = 5;
    ref int z = ref Max(ref x, ref y);
    Console.WriteLine($"{z} is the max of {x} and {y}");
    ...
}
```

This is the message returned:

5 is the max of 4 and 5
