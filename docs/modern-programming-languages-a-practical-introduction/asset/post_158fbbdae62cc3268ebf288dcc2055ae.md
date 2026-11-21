
Throwable is the root of this part of the hierarchy. It is derived directly from Object. Java will not throw an object unless it is of a class descended from Throwable. The Error class is the superclass for system-generated exceptions that are serious and usually cannot be recovered from. Classes derived from Error include ClassFormatError (one of the .class files for the program is corrupt), StackOverflowError (the language system has run out of space for activation records), and OutOfMemoryError.

The class Exception is the superclass for the more ordinary exceptions, those that a program might want to catch and recover from. The class RuntimeException, derived from Exception, is the superclass for “normal” system-generated exceptions, including all those in the previous table. You can also add your own exceptions to this hierarchy. Usually, exception classes you create will be derived from Exception. More will be said about creating and throwing your own exceptions below. First let’s look at the basic mechanism for catching exceptions.

## 17.3 Catching Exceptions

The try statement is used to handle exceptions in Java. In its simplest form, it contains two compound statements: the first to execute and the second to execute only if an exception is thrown from the first. The syntax looks like this:

```
<try-statement> ::= <try-part> <catch-part>
<try-part> ::= try <compound-statement>
<catch-part> ::= catch (<type> <variable-name>) <compound-statement>
```

(This is a little simplified. The full syntax will be shown later in this chapter.) The <type> must be a class name that is Throwable or one of its descendants. Java executes the <compound-statement> in the <try-part>. If no exception occurs, it ignores everything in the <catch-part>. However, if an exception object is thrown during the execution of the <try-part> and if that object has the given <type>, Java executes the <compound-statement> in the <catch-part>. (You will see what the <variable-name> part is for later.)

For example, here is a modification of the program in the introduction to this chapter. It uses an exception handler to print a special message in case of division by zero.

```
public class Test {
   public static void main(String[] args) {
      try {
         int i = Integer.parseInt(args[0]);
         int j = Integer.parseInt(args[1]);
         System.out.println(i / j);
      }
      catch (ArithmeticException a) {
         System.out.println("You're dividing by zero!");
      }
   }
}
```

When this program is run, it handles any ArithmeticException itself. Other exceptions still get the language system's default behavior:

```
> java Test 6 3
2
> java Test 6 0
You're dividing by zero!
> java Test
Exception in thread "main"
java.lang.ArrayIndexOutOfBoundsException: 0
at Test.main(Test.java:4)
```

By specifying the type of exception in the catch part, you can choose to catch a broader or narrower category of exceptions. By specifying RuntimeException, for example, this example program would have caught the ArrayIndexOutOfBoundsException as well as the ArithmeticException, because they are both subclasses of RuntimeException. By specifying Throwable, the program would have caught all possible exceptions. (This is rarely a good idea, since serious errors like an OutOfMemoryError can leave the language system unable to continue executing the program properly, in spite of attempts at exception handling.)

A try statement can be just another in a sequence of Java statements. If no exception occurs, or if an exception occurs and is handled by the catch part, Java then continues with the next statement following the try statement. Consider this fragment:

```
System.out.print("1, ");
try {
   String s = null;
   s.length();
}
catch (NullPointerException e) {
   System.out.print("2, ");
}
System.out.println("3");
```

When run, it prints the line "1, 2, 3.".

The try statement guards not just the textual body of the try block, but the whole period of its execution, including the execution of any methods that it might call. Suppose a method f calls a method g from within a try block:

```
void f() {
    try {
        g();
    }
    catch (ArithmeticException a) {
        ...
    }
}
```

If g throws an ArithmeticException that it does not handle, f's catch block is executed. In fact, the point of the throw can be separated from the point of the catch by any number of method invocations. Suppose g calls another method h, and h calls i, and so on, so that at runtime there is a stack of activation records like this:

![](img/59c71329d91531d37012d04b9ebf1704_344_0.png)

Suppose z throws an ArithmeticException. If the throw occurs within a suitable try block in z—one with a catch for ArithmeticException or some superclass of it—the exception is handled by that catch block and the execution of z continues. If the throw does not occur within a suitable try block, the exception is not caught in z. z is halted and its activation record is popped off the stack. That is not the end of the story. z's caller y then gets a chance to catch the exception. If y's call to z is made from inside a suitable try block, the exception is handled by the corresponding catch block and the execution of y continues. If the exception is not caught in y, y is halted and its activation record is popped off. Then y’s caller gets a chance at catching the exception, and so on all the way back to f. f definitely did make its call to g from within a suitable try block. So if none of the other methods catch the ArithmeticException that was thrown from z, f will catch it.

This kind of long-distance throw is one of the big advantages of exception handling. Without it, how would you get all the method invocations from g through z to give up after an error condition observed by z? You would have to give every method, g through z, explicitly check whether an error condition requires them to return immediately. For example, you might have the method z set a global flag signaling the error condition and have all the other methods check that flag after every method call. Exception handling can simplify programs that need this kind of behavior, as you will see if you do Exercise 2.

Notice that a catch block specifies the class of exception it catches. An exception that is not of that class (or a derived class) will not be caught there. If you want to catch more than one kind of exception, you could specify a superclass that all the exceptions you are interested in have in common, such as RuntimeException. But to handle different exceptions differently, you would normally include multiple catch blocks. You just list more than one <catch-part> after the same <try-part>. The syntax looks like this:

```
<try-statement> ::= <try-part> <catch-parts>
<try-part> ::= try <compound-statement>
<catch-parts> ::= <catch-part> <catch-parts> | <catch-part>
<catch-part> ::= catch (<type> <variable-name>) <compound-statement>
```

(This is still a little simplified, but the full syntax is coming.) For example, separate handling for the ArrayIndexOutOfBoundsException could be added to the previous example, like this:

```
public static void main(String[] args) {
    try {
        int i = Integer.parseInt(args[0]);
        int j = Integer.parseInt(args[1]);
        System.out.println(i / j);
    }
    catch (ArithmeticException a) {
        System.out.println("You're dividing by zero!");
    }
    catch (ArrayIndexOutOfBoundsException a) {
        System.out.println("Requires two parameters.");
    }
}
```

What if an exception is thrown whose class matches the type for two or more different catch blocks? Consider this code:

```
public static void main(String[] args) {
    try {
        int i = Integer.parseInt(args[0]);
        int j = Integer.parseInt(args[1]);
        System.out.println(i / j);
    } catch (ArithmeticException a) {
        System.out.println("You're dividing by zero!");
    }
    catch (ArrayIndexOutOfBoundsException a) {
        System.out.println("Requires two parameters.");
    }
    catch (RuntimeException a) {
        System.out.println("Runtime exception.");
    }
}
```

If this code is run with the command java Test 6 0, it throws an ArithmeticException. Since ArithmeticException is derived from RuntimeException, both the first and the third catch blocks have matching types. Which one executes—or do they both execute?

```
> java Test 6 0
You're dividing by zero!
```

Only the first one executes. Java executes at most one catch block—the first one that matches the exception. The example above shows a common pattern, with special handling for specific RuntimeException subclasses followed by a general catch block that covers the rest.

Incidentally, a Java compiler will not allow unreachable catch blocks. For example, if the catch blocks in the example were reordered to put the one for RuntimeException first, the other two catch blocks would be unreachable. Since any ArithmeticException or ArrayIndexOutOfBoundsException is a RuntimeException, the first catch block would always match the exception and the other two would never have a chance. A Java compiler will give an error message for such code. (This is a general property of Java compilers. They do not allow unreachable code. This is not up to the language implementation, but is part of the language specification.)
