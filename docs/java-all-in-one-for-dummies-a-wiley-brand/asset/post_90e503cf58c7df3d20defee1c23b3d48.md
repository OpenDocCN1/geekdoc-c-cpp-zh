
## Declaring instance variables

An instance variable is similar to a class variable but doesn't specify the word static in its declaration. As the name suggests, instance variables are associated with instances of classes. As a result, you can use them only when you create an instance of a class. Because static methods aren't associated with an instance of the class, you can't use an instance variable in a static method — and that includes the main method.

The following example program won't compile:

```java
public class HelloApp
{
    String helloMessage; // error -- should use static keyword

    public static void main(String[] args)
    {
        helloMessage = "Hello, World!";
        System.out.println(helloMessage); // will not compile
    }
}
```

If you attempt to compile this program, you get the following error messages:

```
C:\Java\HelloApp.java:7: non-static variable helloMessage cannot be referenced
from a static context
        helloMessage = "Hello, World!";
                    ^
C:\Java\HelloApp.java:8: non-static variable helloMessage cannot be referenced
from a static context
        System.out.println(helloMessage);
                    ^
```

Both of these errors occur because the main method is static, so it can't access instance variables.

Instance variables are useful whenever you create your own classes, but because I don't cover that topic until Book III, you won't see many examples of instance methods in the remainder of the chapters in Book II.

## Declaring local variables

A local variable is a variable that's declared within the body of a method. Then you can use the variable only within that method. Other methods in the class aren't even aware that the variable exists.

Here's a version of the HelloApp class in which the helloMessage variable is declared as a local variable:

```java
public class HelloApp
{
    public static void main(String[] args)
    {
        String helloMessage;
        helloMessage = "Hello, World!";
        System.out.println(helloMessage);
    }
}
```

Note that you don't specify `static` on a declaration for a local variable. If you do, the compiler generates an error message and refuses to compile your program. Local variables always exist in the context of a method, and they exist only while that method is executing. As a result, whether or not an instance of the class has been created is irrelevant.

Unlike class and instance variables, a local variable is fussy about where you position the declaration for it. In particular, you must place the declaration before the first statement that actually uses the variable. Thus the following program won't compile:

```java
public class HelloApp
{
   public static void main(String[] args)
   {
      helloMessage = "Hello, World!"; // error -- helloMessage
      System.out.println(helloMessage); // is not yet declared
      String helloMessage;
   }
}
```

When it gets to the first line of the main method, the compiler generates two error messages complaining that it can't find the symbol "helloMessage". That's because the symbol hasn't been declared.

Although most local variables are declared near the beginning of a method's body, you can also declare local variables within smaller blocks of code marked by braces. This will make more sense to you when you read about statements that use blocks, such as if and for statements. But here's an example:

```java
if (taxRate > 0)
{
   double taxAmount;
   taxAmount = subTotal * taxRate;
   total = subTotal + total;
}
```

Here the variable taxAmount exists only within the set of braces that belongs to the if statement.

## Initializing Variables

In Java, local variables are not given initial default values. The compiler checks to make sure that you have assigned a value before you use a local variable. The following example program won't compile:

```java
public class TestApp
{
    public static void main(String[] args)
    {
        int i;
        System.out.println("The value of i is " + i);
    }
}
```

If you try to compile this program, you get the following error message:

```
C:\Java\testApp.java:6: variable i might not have been initialized
System.out.println("The value of i is " + i);
                                ^
```

To avoid this error message, you must initialize local variables before you use them. You can do that by using an assignment statement or an initializer, as I describe in the following sections.

Unlike local variables, class variables and instance variables are given default values. Numeric types are automatically initialized to zero, and String variables are initialized to empty strings. As a result, you don't have to initialize a class variable or an instance variable, although you can if you want them to have an initial value other than the default.

### Initializing variables with assignment statements

One way to initialize a variable is to code an assignment statement following the variable declaration. Assignment statements have this general form:

```
variable = expression;
```

Here, the expression can be any Java expression that yields a value of the same type as the variable. Here's a version of the main method from the previous example that correctly initializes the i variable before using it:

```java
public static void main(String[] args)
{
    int i;
    i = 0;
    System.out.println("i is " + i);
}
```

In this example, the variable is initialized to a value of zero before the println method is called to print the variable's value.

You find out a lot more about expressions in Book II, Chapter 3. For now, you can just use simple literal values, such as 0 in this example.

### Initializing variables with initializers

Java also allows you to initialize a variable on the same statement that declares the variable. To do that, you use an initializer, which has the following general form:

```
type name = expression;
```

In effect, the initializer lets you combine a declaration and an assignment statement into one concise statement. Here are some examples:

```
int x = 0;
String lastName = "Romeo";
double radius = 15.4;
```

In each case, the variable is both declared and initialized in a single statement.

When you declare more than one variable in a single statement, each variable can have its own initializer. The following code declares variables named x and y, and initializes x to 5 and y to 10:

```
int x = 5, y = 10;
```

![](img/a7a3ea72276c112c1453bb006c12f3e8_90_0.png)

When you declare two class or instance variables in a single statement but use only one initializer, you can mistakenly think that the initializer applies to both variables. Consider this statement:

```
static int x, y = 5;
```

Here you might think that both x and y would initialize to 5. But the initializer applies only to y, so x is initialized to its default value, 0. (If you make this mistake with a local variable, the compiler displays an error message for the first statement that uses the x variable because it isn't properly initialized.)

### Using Final Variables ( Constants )

A final variable, also called a constant, is a variable whose value you can't change after it's been initialized. To declare a final variable, you add the final keyword to the variable declaration, like this:

```
final int WEEKDAYS = 5;
```

Although you can create final local variables, most final variables are class or instance variables. To create a final class variable (sometimes called a class constant), add `static final` (not `final static`) to the declaration, as follows:

```
static final int WEEKDAYS = 5;
```

Although it isn't required, using all capital letters for final variable names is common. When you do so, you can easily spot the use of final variables in your programs.

![](img/a7a3ea72276c112c1453bb006c12f3e8_91_0.png)

Constants are useful for values that are used in several places throughout a program and that don't change during the course of the program. Suppose that you're writing a game that features bouncing balls, and you want the balls always to have a radius of 6 pixels. This program probably needs to use the ball diameter in several places — to draw the ball onscreen, to determine whether the ball has hit a wall, to determine whether the ball has hit another ball, and so on. Rather than just specify 6 whenever you need the ball's radius, you can set up a class constant named `BALL_RADIUS`, like this:

```
static final int BALL_RADIUS = 6;
```

Using a class constant has two advantages:

- If you decide later that the radius of the balls should be 7, you make the change in just one place: the initializer for the `BALL_RADIUS` constant.
- The constant also documents the inner workings of your program. The operation of a complicated calculation that uses the ball's radius is easier to understand if it specifies `BALL_RADIUS` rather than 6, for example.

### Working with Primitive Data Types

The term *data type* refers to the type of data that can be stored in a variable. Java is sometimes called a *strongly typed* language because when you declare a variable, you must specify the variable's type. Then the compiler ensures that you don't try to assign data of the wrong type to the variable. The following example code generates a compiler error:

```java
int x;
x = 3.1415;
```

Because x is declared as a variable of type `int` (which holds whole numbers), you can't assign the value 3.1415 to it.
