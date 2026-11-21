# & Event Handling

+   1. An action such as a key press or button click raises an event.
+   2. A method that performs a task in response to an event is an event handler.
+   3. The control that generates an event is an event receiver.

The false statement is #3. The control that generates an event is an event sender.

# Understanding Delegates

A **delegate** is an object that contains a reference to a method; object-oriented programmers would say that a delegate encapsulates a method. In government, a delegate is a representative that you authorize to make choices for you. For example, you select a delegate to a presidential nominating convention. When human delegates arrive at a convention, they are free to make last-minute choices based on current conditions. Similarly, C# delegates provide a way for a program to take alternative courses that are not determined until runtime. When you write a method, you do not always know which actions will occur at runtime, so you give your delegates authority to run the correct methods.

> In Chapter 1, you learned that encapsulation is a basic feature of object-oriented programming. Recall that encapsulation is the technique of packaging an object's attributes and methods into a cohesive unit that can then be used as an undivided entity.

After you have instantiated a C# delegate, you can pass this object to a method, which then can call the method referenced within the delegate. In other words, a delegate provides a way to pass a reference to a method as an argument to another method. For example, if `de1` is a delegate that contains a reference to the method `M1()`, you can pass `de1` to a new method named `MyMethod()`. Alternatively, you could create a delegate named `de1` that contains a reference to a method named `M2()` and then pass this version to `MyMethod()`. When you write `MyMethod()`, you do not have to know whether it will call `M1()` or `M2()`; you only need to know that it will call whatever method is referenced within `de1`.

A C# delegate is similar to a function pointer in C++. A function pointer is a variable that holds a method's memory address. In the C++ programming language, you pass a method's address to another method using a pointer variable. Java does not allow function pointers because they are dangerous—if the program alters the address, you might inadvertently execute the wrong method. C# provides a compromise between the dangers of C++ pointers and the Java ban on passing functions. Delegates allow flexible method calls, but they remain secure because you cannot alter the method addresses.