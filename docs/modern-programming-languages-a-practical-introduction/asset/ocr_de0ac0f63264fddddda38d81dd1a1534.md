is not caught in y, y is halted and its activation record is popped off. Then y’s caller gets a chance at catching the exception, and so on all the way back to f. f definitely did make its call to g from within a suitable try block. So if none of the other methods catch the ArithmeticException that was thrown from z, f will catch it.

This kind of long-distance throw is one of the big advantages of exception handling. Without it, how would you get all the method invocations from g through z to give up after an error condition observed by z? You would have to give every method, g through z, explicitly check whether an error condition requires them to return immediately. For example, you might have the method z set a global flag signaling the error condition and have all the other methods check that flag after every method call. Exception handling can simplify programs that need this kind of behavior, as you will see if you do Exercise 2.

Notice that a catch block specifies the class of exception it catches. An exception that is not of that class (or a derived class) will not be caught there. If you want to catch more than one kind of exception, you could specify a superclass that all the exceptions you are interested in have in common, such as RuntimeException. But to handle different exceptions differently, you would normally include multiple catch blocks. You just list more than one <catch-part> after the same <try-part>. The syntax looks like this:

```
<try-statement> ::= <try-part> <catch-parts>
<try-part> ::= try <compound-statement>
<catch-parts> ::= <catch-part> <catch-parts> | <catch-part>
<catch-part> ::= catch <type> <variable-name>) <compound-statement>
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