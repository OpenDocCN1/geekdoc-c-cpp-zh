
for (int i = 0; i < 10; i++)
{
    int arrayLength = (i + 1) << 10;
    int[] arr = ArrayPool<int>.Shared.Rent(arrayLength);
    Console.WriteLine($"requested an array of {arrayLength} " +
        $"and received {arr.Length}");
    //...
}

The Rent method returns an array with at least the requested number of elements. The array returned could have more memory available. The shared pool keeps arrays with at least 16 elements. The element count of the arrays managed always duplicates—for example, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096, 8192 elements and so on.

When you run the application, you can see that larger arrays are returned if the requested array size doesn't fit the arrays managed by the pool:

```
requested an array of 1024 and received 1024
requested an array of 2048 and received 2048
requested an array of 4096 and received 4096
requested an array of 4096 and received 4096
requested an array of 4096 and received 4096
requested an array of 5120 and received 8192
requested an array of 6144 and received 8192
requested an array of 7168 and received 8192
requested an array of 8192 and received 8192
requested an array of 9152 and received 16384
requested an array of 10240 and received 16384
```

## Returning Memory to the Pool

After you no longer need the array, you can return it to the pool. After the array is returned, you can later reuse it by another rent.

You return the array to the pool by invoking the Return method of the array pool and passing the array to the Return method. With an optional parameter, you can specify if the array should be cleared before it is returned to the pool. Without clearing it, the next one renting an array from the pool could read the data. Clearing the data, you avoid this, but you need more CPU time (code file: ArrayPoolSample/Program.cs):

```
ArrayPool<int>.Shared.Return(arr, clearArray: true);
```

> NOTE Information about the garbage collector and how to get information about memory addresses is in Chapter 17, “Managed and Unmanaged Memory.”

## SUMMARY

In this chapter, you've seen the C# notation to create and use simple, multidimensional, and jagged arrays. The Array class is used behind the scenes of C# arrays, enabling you to invoke properties and methods of this class with array variables.

You've seen how to sort elements in array by using the IComparable and IComparer interfaces; and you've learned how to create and use enumerators, the interfaces IEnumerable and IEnumerator, and the yield statement.

The last sections of this chapter show you how to efficiently use arrays with Span<T> and ArrayPool.

The next chapter gets into details of more important features of C#: delegates, lambdas, and events.

## Delegates, Lambdas, and Events

### WHAT'S IN THIS CHAPTER?

- Delegates
- Lambda expressions
- Closures
- Events

### WROX.COM CODE DOWNLOADS FOR THIS CHAPTER

The Wrox.com code downloads for this chapter are found at www.wrox.com on the Download Code tab. The source code is also available at https://github.com/ProfessionalCSharp/ProfessionalCSharp7 in the directory Delegates.

The code for this chapter is divided into the following major examples:

- Simple Delegates
- Bubble Sorter
- Lambda Expressions
- Events Sample

### REFERENCING METHODS

Delegates are the .NET variant of addresses to methods. Compare this to C++, where a function pointer is nothing more than a pointer to a memory location that is not type-safe. You have no idea what a pointer is really pointing to, and items such as parameters and return types are not known. This is completely different with .NET; delegates are type-safe classes that define the return types and types of parameters. The delegate class not only contains a reference to a method, but can hold references to multiple methods.

Lambda expressions are directly related to delegates. When the parameter is a delegate type, you can use a lambda expression to implement a method that's referenced from the delegate.

This chapter explains the basics of delegates and lambda expressions, and shows you how to implement methods called by delegates with lambda expressions. It also demonstrates how .NET uses delegates as the means of implementing events.

## DELEGATES

Delegates exist for situations in which you want to pass methods around to other methods. To see what that means, consider this line of code:

```
int i = int.Parse("99");
```

You are so used to passing data to methods as parameters, as in this example, that you don't consciously think about it, so the idea of passing methods around instead of data might sound a little strange. However, sometimes you have a method that does something, and rather than operate on data, the method might need to do something that involves another method. To complicate things further, you do not know at compile time what this second method is. That information is available only at runtime and hence needs to be passed in as a parameter to the first method. That might sound confusing, but it should become clearer with a couple of examples:

- Threads and tasks—It is possible in C# to tell the computer to start a new sequence of execution in parallel with what it is currently doing. Such a sequence is known as a Thread, and you start one using the Start method on an instance of one of the base classes, System.Threading.Thread. If you tell the computer to start a new sequence of execution, you must tell it where to start that sequence; that is, you must tell it which method to execute. You can call any method you like, but the constructor of the Thread class takes a parameter that defines the method to be invoked by the thread.

- Generic library classes—Many libraries contain code to perform various standard tasks. It is usually possible for these libraries to be self-contained, in the sense that you know when you write to the library exactly how the task must be performed. However, sometimes the task contains a subtask, which only the individual client code that uses the library knows how to perform. For example, say that you want to write a class that takes an array of objects and sorts them in ascending order. Part of the sorting process involves repeatedly taking two of the objects in the array and comparing them to see which one should come first. If you want to make the class capable of sorting arrays of any object, there is no way that it can tell in advance how to do this comparison. The client code that hands your class the array of objects must also tell your class how to do this comparison for the particular objects it wants sorted. The client code has to pass your class details of an appropriate method that can be called to do the comparison.

- Events—The general idea here is that often you have code that needs to be informed when some event takes place. GUI programming is full of situations like this. When the event is raised, the runtime needs to know what method should be executed. This is done by passing the method that handles the event as a parameter to a delegate. This is discussed later in this chapter.

In C and C++, you can just take the address of a function and pass it as a parameter. There's no type safety with C. You can pass any function to a method where a function pointer is required. Unfortunately, this direct approach not only causes some problems with type safety but also neglects the fact that when you are doing object-oriented programming, methods rarely exist in isolation; they usually need to be associated with a class instance before they can be called. Because of these problems, the .NET Framework does not syntactically permit this direct approach. Instead, if you want to pass methods around, you wrap the details of the method in a new kind of object: a delegate. Delegates, quite simply, are a special type of object—special in the sense that, whereas all the objects defined up to now contain data, a delegate contains the address of a method, or the address of multiple methods.

## Declaring Delegates

When you want to use a class in C#, you do so in two stages. First, you need to define the class—that is, you need to tell the compiler what fields and methods make up the class. Then (unless you are using only static methods), you instantiate an object of that class. With delegates it is the same process. You start by declaring the delegates you want to use. Declaring delegates means telling the compiler what kind of method a delegate of that type will represent. Then you create one or more instances of that delegate. Behind the scenes, the compiler creates a class that represents the delegate.

The syntax for declaring delegates looks like this:

```
delegate void IntMethodInvoker(int x);
```

This declares a delegate called IntMethodInvoker, and indicates that each instance of this delegate can hold a reference to a method that takes one int parameter and returns void. The crucial point to understand about delegates is that they are type-safe. When you define the delegate, you provide full details about the signature and the return type of the method that it represents.

> NOTE One good way to understand delegates is to think of a delegate as something that gives a name to a method signature and the return type.

Suppose that you want to define a delegate called TwoLongsOp that represents a method that takes two longs as its parameters and returns a double. You could do so like this:

```
delegate double TwoLongsOp(long first, long second);
```

Or, to define a delegate that represents a method that takes no parameters and returns a string, you might write this:

```
delegate string GetAString();
```

The syntax is similar to that for a method definition, except there is no method body and the definition is prefixed with the keyword delegate. Because what you are doing here is basically defining a new class, you can define a delegate in any of the same places that you would define a class—that is to say, either inside another class, outside of any class, or in a namespace as a top-level object. Depending on how visible you want your definition to be, and the scope of the delegate, you can apply any of the normal access modifiers to delegate definitions—public, private, protected, and so on:

```
public delegate string GetAString();
```

> NOTE We really mean what we say when we describe defining a delegate as defining a new class. Delegates are implemented as classes derived from the class System.MulticastDelegate, which is derived from the base class Delegate. The C# compiler is aware of this class and uses its delegate syntax to hide the details of the operation of this class. This is another good example of how C# works in conjunction with the base classes to make programming as easy as possible.

After you have defined a delegate, you can create an instance of it so that you can use it to store details about a particular method.
