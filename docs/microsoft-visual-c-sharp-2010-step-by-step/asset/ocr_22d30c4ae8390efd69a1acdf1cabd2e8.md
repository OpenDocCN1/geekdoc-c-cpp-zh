# The Generics Solution

C# provides generics to remove the need for casting, improve type safety, reduce the amount of boxing required, and make it easier to create generalized classes and methods. Generic classes and methods accept type parameters, which specify the type of objects that they operate on. The .NET Framework class library includes generic versions of many of the collection classes and interfaces in the System.Collections.Generic namespace. The following code example shows how to use the generic Queue class found in this namespace to create a queue of Circle objects:

```
using System.Collections.Generic;
...
Queue<Circle> myQueue = new Queue<Circle>();
Circle myCircle = new Circle();
myQueue.Enqueue(myCircle);
...
myCircle = myQueue.Dequeue();
```

There are two new things to note about the code in the preceding example:

+   - The use of the type parameter between the angle brackets, <Circle>, when declaring the myQueue variable
+   - The lack of a cast when executing the Dequeue method

The type parameter in angle brackets specifies the type of objects accepted by the queue. All references to methods in this queue automatically expect to use this type rather than object, rendering unnecessary the cast to the Circle type when invoking the Dequeue method. The compiler checks to ensure that types are not accidentally mixed and generates an error at compile time rather than at run time if you try to dequeue an item from circleQueue into a Clock object, for example.

If you examine the description of the generic Queue class in the Microsoft Visual Studio 2010 documentation, you will notice that it is defined as follows:

```
public class Queue<T> : ...
```

The T identifies the type parameter and acts as a placeholder for a real type at compile time. When you write code to instantiate a generic Queue, you provide the type that should be substituted for T (Circle in the preceding example). Furthermore, if you then look at the methods of the Queue<T> class, you will observe that some of them, such as Enqueue and Dequeue, specify T as a parameter type or return value:

```
public void Enqueue ( T item );
public T Dequeue();
```