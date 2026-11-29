These are primitive data types, part of the **Common Type System (CTS)** natively understood by all .NET language compilers, and collectively called **Value Types**. Any of these data types or struct definitions are usually stored on the stack.

On the other hand, instances of everything you have defined, including:

+   - classes
+   - interfaces
+   - delegates
+   - strings
+   - instances of "object"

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