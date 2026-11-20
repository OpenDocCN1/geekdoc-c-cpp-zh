
## 6.5 Notes on Declaring and Using Methods

## Calling Methods

There are three ways to call a method:

- 1. Using a method name by itself to call another method of the same class—such as maximum(number1, number2, number3) in line 18 of Fig. 6.3.
- 2. Using a variable that contains a reference to an object, followed by a dot (.) and the method name to call a non-static method of the referenced object—such as the method call in line 14 of Fig. 3.2, myAccount.getName(), which calls a method of class Account from the main method of AccountTest. Non-static methods are typically called instance methods.
- 3. Using the class name and a dot (.) to call a static method of a class—such as Math.sqrt(900.0) in Section 6.3.

## Returning from Methods

There are three ways to return control to the statement that calls a method:

- When the method-ending right brace is reached in a method with return type void.
- When the following statement executes in a method with return type void
- When the method returns a result with a statement of the following form in which the expression is evaluated and its result (and control) are returned to the caller:

```
return;
```

```
return expression;
```

> Common Programming Error 6.4
> Declaring a method outside the body of a class declaration or inside the body of another method is a syntax error.

> Common Programming Error 6.5
> Declaring a local variable in a method with the same name as one of the method's parameters is a compilation error.

> Common Programming Error 6.6
> Forgetting to return a value from a method that should return a value is a compilation error. If a return type other than void is specified, the method must contain a return statement that returns a value consistent with the method's return type. Returning a value from a method whose return type has been declared void is a compilation error.

## static Methods Can Access Only the Class's Other static Members Directly

A static method can call directly (that is, using the method name by itself) only other static methods of the same class and can manipulate directly only static variables in the same class. To access a class's instance variables and instance methods (that is, its non-static members), a static method must use a reference to an object of that class. Instance methods can access all fields (static variables and instance variables) and methods of the class.

Many objects of a class, each with its own copies of the instance variables, may exist at the same time. Suppose a static method were to invoke a non-static method directly. How would the method know which object’s instance variables to manipulate? What would happen if no objects of the class existed at the time the non-static method was invoked?

## 6.6 Method-Call Stack and Activation Records

To understand how Java performs method calls, we first need to consider a data structure (i.e., collection of related data items) known as a stack. Think of a stack as analogous to a pile of dishes. When a dish is placed on the pile, it’s placed at the top—referred to as pushing the dish onto the stack. Similarly, when a dish is removed from the pile, it’s removed from the top—referred to as popping the dish off the stack. Stacks are known as last-in, first-out (LIFO) data structures—the last item pushed (inserted) on the stack is the first item popped (removed) from the stack.

### 6.6.1 Method-Call Stack

One of the most important mechanisms for computer science students to understand is the method-call stack (sometimes referred to as the program-execution stack). This data structure—working “behind the scenes”—supports the method-call/return mechanism. It also supports the creation, maintenance and destruction of each called method’s local variables. Last-in, first-out (LIFO) behavior is exactly what a method needs in order to return to the method that called it.

### 6.6.2 Stack Frames

As each method is called, it may, in turn, call other methods, which may, in turn, call other methods—all before any of the methods return. Each method eventually must return control to the method that called it. So, somehow, the system must keep track of the return addresses that each method needs in order to return control to the method that called it. The method-call stack is the perfect data structure for handling this information. Each time a method calls another method, an entry is pushed onto the stack. This entry, called a stack frame or an activation record, contains the return address that the called method needs in order to return to the calling method. It also contains some additional information we’ll soon discuss. If the called method simply returns instead of calling another method before returning, the stack frame for the method call is popped, and control transfers to the return address in the popped stack frame.

The beauty of the call stack is that each called method always finds the information it needs to return to its caller at the top of the call stack. And, if a method makes a call to another method, a stack frame for the new method call is simply pushed onto the call stack. Thus, the return address required by the newly called method to return to its caller is now located at the top of the stack.

### 6.6.3 Local Variables and Stack Frames

The stack frames have another important responsibility. Most methods have local variables—parameters and any local variables the method declares. Local variables need to exist while a method is executing. They need to remain active if the method makes calls to other methods. But when a called method returns to its caller, the called method's local variables need to “go away.” The called method's stack frame is a perfect place to reserve the memory for the called method's local variables. That stack frame exists as long as the called method is active. When that method returns—and no longer needs its local variables—its stack frame is popped from the stack, and those local variables no longer exist.

### 6.6.4 Stack Overflow

Of course, the amount of memory in a computer is finite, so only a certain amount of memory can be used to store activation records on the method-call stack. If more method calls occur than can have their activation records stored on the method-call stack, a fatal error known as stack overflow occurs¹—this typically is caused by infinite recursion (Chapter 18).

## 6.7 Argument Promotion and Casting

Another important feature of method calls is argument promotion—converting an argument's value, if possible, to the type that the method expects to receive in its corresponding parameter. For example, a program can call Math method sqrt with an int argument even though a double argument is expected. The statement

```
System.out.println(Math.sqrt(4));
```

correctly evaluates Math.sqrt(4) and prints the value 2.0. The method declaration's parameter list causes Java to convert the int value 4 to the double value 4.0 before passing the value to method sqrt. Such conversions may lead to compilation errors if Java's promotion rules are not satisfied. These rules specify which conversions are allowed—that is, which ones can be performed without losing data. In the sqrt example above, an int is converted to a double without changing its value. However, converting a double to an int truncates the fractional part of the double's value—thus, part of the value is lost. Converting large integer types to small integer types (for example, long to int, or int to short) may also result in changed values.

The promotion rules apply to expressions containing values of two or more primitive types and to primitive-type values passed as arguments to methods. Each value is promoted to the “highest” type in the expression. Actually, the expression uses a temporary copy of each value—the types of the original values remain unchanged. Figure 6.4 lists the primitive types and the types to which each can be promoted. The valid promotions for a given type are always to a type higher in the table. For example, an int can be promoted to the higher types long, float and double.

Converting values to types lower in the table of Fig. 6.4 will result in different values if the lower type cannot represent the value of the higher type (for example, the int value 200000 cannot be represented as a short, and any floating-point number with digits after its decimal point cannot be represented in an integer type such as long, int or short). Therefore, in cases where information may be lost due to conversion, the Java compiler requires you to use a cast operator (introduced in Section 4.10) to explicitly force

- 1. This is how the website stackoverflow.com got its name. This is a great website for getting answers to your programming questions.
