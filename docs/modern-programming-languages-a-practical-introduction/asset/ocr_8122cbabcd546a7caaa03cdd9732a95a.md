| Java Exception | Code to Cause It |
|---|---|
| NullPointerException | String s = null; s.length(); |
| ArithmeticException | int a = 3; int b = 0; int q = a / b; |
| ArrayIndexOutOfBoundsException | int[] a = new int[10]; a[10]; |
| ClassCastException | Object x = new Integer(1); String s = (String) x; |
| StringIndexOutOfBoundsException | String s = "Hello"; s.charAt(5); |

You can also create your own kinds of exceptions. But before getting into that, what exactly is an exception?

As you might guess, since Java is an object-oriented language, an exception is an object. The names of exceptions, like NullPointerException, are the names of classes. The exceptions themselves are objects of those classes. When something happens that causes an exception, like the code samples in the previous table, Java automatically creates an object of the appropriate class and throws that object. If the program has not taken any steps to catch the exception, the program terminates and the language system gives an error message like those in the introduction to this chapter.

There is a special part of the class hierarchy for objects that can be thrown as exceptions. To be throwable, an object must be of a class that inherits from the pre-defined class Throwable. Throwable has a couple of special subclasses as well. Here are the roots of that part of the class hierarchy:

![](bbox=[0.38, 0.66, 0.62, 0.81])