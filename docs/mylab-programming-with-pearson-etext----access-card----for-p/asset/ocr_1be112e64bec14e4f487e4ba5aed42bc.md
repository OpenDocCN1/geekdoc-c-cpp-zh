As the name suggests, when something is “thrown,” something goes from one place to another place. In C++, what goes from one place to another is the flow of control (as well as the value thrown). When an exception is thrown, the code in the surrounding **try block** stops executing and another portion of code, known as a **catch block**, begins execution. This executing of the **catch block** is called catching the exception or handling the exception. When an exception is thrown, it should ultimately be handled by (caught by) some **catch block**. In Display 16.2, the appropriate **catch block** immediately follows the **try block**. We repeat the **catch block** here:

```
catch(int e)
{
    cout << e << " donuts, and No Milk!\n"
         << "Go buy some milk.\n";
}
```

This **catch block** looks very much like a function definition that has a parameter of a type **int**. It is not a function definition, but in some ways, a **catch block** is like a function. It is a separate piece of code that is executed when your program encounters (and executes) the following (within the preceding **try block**):

```
throw Some_int;
```

So, this **throw** statement is similar to a function call, but instead of calling a function, it calls the **catch block** and says to execute the code in the **catch block**. A **catch block** is often referred to as an **exception handler**, which is a term that suggests that a **catch block** has a function-like nature.

What is that identifier **e** in the following line from a **catch block**?

```
catch(int e)
```

That identifier **e** looks like a parameter and acts very much like a parameter. So, we will call this **e** the **catch-block parameter**. (But remember, this does not mean that the **catch block** is a function.) The **catch-block parameter** does two things:

+   1. The **catch-block parameter** is preceded by a type name that specifies what kind of thrown value the **catch block** can catch.

+   2. The **catch-block parameter** gives you a name for the thrown value that is caught, so you can write code in the **catch block** that does things with the thrown value that is caught.

We will discuss these two functions of the **catch-block parameter** in reverse order. In this subsection, we will discuss using the **catch-block parameter** as a name for the value that was thrown and is caught. In the subsection entitled “Multiple Throws and Catches,” later in this chapter, we will discuss which **catch block** (which exception handler) will process a value that is thrown. Our