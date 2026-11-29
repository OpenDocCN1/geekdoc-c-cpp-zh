
## Section 1: Introduction to .NET Memory Management

### Chapter 1: Prelude

The .NET Framework is a masterpiece of software engineering. It’s so good that you can start writing code with little or no knowledge of the fundamental workings that underpin it. Difficult things like memory management are largely taken care of, allowing you to focus on the code itself and what you want it to do. “You don’t have to worry about memory allocation in .NET” is a common misconception. As a result, .NET languages like C# and VB.NET are easier to learn, and many developers have successfully transferred their skills to the .NET technology stack.

The downside of this arrangement is that you develop a fantastic knowledge of language syntax and useful framework classes, but little or no understanding of the impact of what you write on performance and memory management. These “knowledge gaps” usually only catch you out at the end of a project when load testing is carried out, or the project goes live and there’s a problem.

There are many thousands of applications out there written by developers with this kind of background. If you’re reading this book, then you may be one of them, and so, to fill in those gaps in your knowledge, we’re going to go on a journey below the surface of memory management within the .NET runtime.

You will learn how an application actually works “under the hood.” When you understand the fundamentals of memory management, you will write better, faster, more efficient code, and be much better prepared when problems appear in one of your applications.

So, to make sure this goes smoothly, we’re going to take it slow and build your knowledge from the ground up. Rather than give you all of the complexity at once, I am going to work towards it, starting with a simplified model and adding complexity over the next few chapters. With this approach, at the end of the book you’ll be confident about all of that memory management stuff you’ve heard of but didn’t quite understand fully.

The truth is, by the end of the book we will have covered memory management right down to the operating system level, but we will be taking it one step at a time. As the saying goes, "a journey of a thousand miles begins with a single step."

### Overview

If you think about it, an application is made up of two things: the code itself, and the data that stores the state of the application during execution. When a .NET application runs, four sections of memory (heaps) are created to be used for storage:

- the Code Heap stores the actual native code instructions after they have been Just in Time compiled (JITed)
- the Small Object Heap (SOH) stores allocated objects that are less than 85 K in size
- the Large Object Heap (LOH) stores allocated objects greater than 85 K (although there are some exceptions, which are covered in Chapter 2)
- finally, there's the Process Heap, but that's another story.

Everything on a heap has an address, and these addresses are used to track program execution and application state changes.

Applications are usually written to encapsulate code into methods and classes, so .NET has to keep track of chains of method calls as well as the data state held within each of those method calls. When a method is called, it has its own cocooned environment where any data variables it creates exist only for the lifetime of the call. A method can also get data from global/static objects, and from the parameters passed to it.

In addition, when one method calls another, the local state of the calling method (variables, parameters) has to be remembered while the method to be called executes. Once the called method finishes, the original state of the caller needs to be restored so that it can continue executing.

To keep track of everything (and there is often quite a lot of “everything”).NET maintains a stack data structure, which it uses to track the state of an execution thread and all the method calls made.

### Stack

So the stack is used to keep track of a method’s data from every other method call. When a method is called, .NET creates a container (a stack frame) that contains all of the data necessary to complete the call, including parameters, locally declared variables and the address of the line of code to execute after the method finishes. For every method call made in a call tree (i.e. one method that calls another, which calls another, and so on) stack containers are stacked on top of each other. When a method completes, its container is removed from the top of the stack and the execution returns to the next line of code within the calling method (with its own stack frame). The frame at the top of the stack is always the one used by the current executing method.

Using this simple mechanism, the state of every method is preserved in between calls to other methods, and they are all kept separate from each other.

In Listing 1.1, Method1 calls Method2, passing an int as a parameter.

```
1  void Method1()
2  {
3      Method2(12);
4      Console.WriteLine(" Goodbye");
5  }
6  void Method2(int testData)
{
 int multiplier=2;
 Console.WriteLine("Value is " + testData.ToString());
 Method3(testData * multiplier);
 }
 void Method3(int data)
 {
 Console.WriteLine("Double " + data.ToString());
 }
```

**Listing 1.1:** Simple method call chain.

To call Method2, the application thread needs first to record an execution return address which will be the next line of code after the call to Method2. When Method2 has completed execution, this address is used to call the next line of code in Method1, which is Line 4. The return address is therefore put on the stack.

Parameters to be passed to Method2 are also placed on the stack. Finally, we are ready to jump our execution to the code address for Method2.

If we put a break point on Line 13 the stack would look something like the one in Figure 1.1. Obviously this is a huge simplification, and addresses wouldn't use code line numbers for return addresses, but hopefully you get the idea.

In Figure 1.1, stack frames for Methods 1, 2, and 3 have been stacked on top of each other, and at the moment the current stack frame is Method3, which is the current executing method. When Method3 completes execution, its stack frame is removed, the execution point moves to Method2 (Line 9 in Listing 1), and execution continues.

A nice simple solution to a complex problem, but don't forget that, if your application has multiple threads, then each thread will have its own stack.

![](img/fe9ef75d4dfc75d35bdec04f02c8b862_17_0.png)

Figure 1.1: Example of a stack frame.

### Heap

So where does the Data Heap come into it? Well, the stack can store variables that are the primitive data types defined by .NET. These include the following types (see http://tinyurl.com/FrameworkOverview):

- Byte
- SByte
- Int64
- Int32
- Int64
- UInt64
- UInt32
- UInt64
- Single
- Double
- Boolean
- Char
- Decimal
- IntPtr
- UIntPtr
- Structs

These are primitive data types, part of the **Common Type System (CTS)** natively understood by all .NET language compilers, and collectively called **Value Types**. Any of these data types or struct definitions are usually stored on the stack.

On the other hand, instances of everything you have defined, including:

- classes
- interfaces
- delegates
- strings
- instances of "object"

... are all referred to as "reference types," and are stored on the heap (the SOH or LOH, depending on their size).

When an instance of a reference type is created (usually involving the **new** keyword), only an **object reference** is stored on stack. The actual instance itself is created on the heap, and its address held on the stack.

Consider the following code:

```
void Method1()
{
    MyClass myObj=new MyClass();
    Console.WriteLine(myObj.Text);
}
```

**Listing 1.2:** Code example using a reference type.

In Listing 1.2, a new instance of the class **MyClass** is created within the Method1 call.
