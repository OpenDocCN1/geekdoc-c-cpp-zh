> This book most often uses the increment and decrement operators with a variable in a stand-alone statement. That is, the variable using the increment or decrement operator will not be part of any expression.

# Output

In the preceding sections, you have seen how to put data into the computer’s memory and how to manipulate that data. We also used certain output statements to show the results. This section explains, in some detail, how to further use output statements to generate the desired results.

> The standard output device is usually the monitor.

In Java, output on the standard output device is accomplished by using the **standard output object** `System.out`. The object `System.out` has access to two methods, `print` and `println`, to output a string on the standard output device.

> As of Java 5.0, you can also use the method `printf` to generate the output of a program. Chapter 3 discusses this method in detail.

The syntax to use the object `System.out` and the methods `print` and `println` is:

```
System.out.print(expression);
System.out.println(expression);
System.out.println();
```

These are **output statements**. The **expression** is evaluated, and its value is printed at the current insertion point on the output device. After outputting the value of **expression**, the method `print` leaves the insertion point after the last character of the value of **expression**, while the method `println` positions the insertion point at the beginning of the next line. Moreover, the statement:

```
System.out.println();
```

only positions the insertion point at the beginning of the next line. In this statement, notice the empty parentheses after `println`. They are still needed even though there is no expression between them.