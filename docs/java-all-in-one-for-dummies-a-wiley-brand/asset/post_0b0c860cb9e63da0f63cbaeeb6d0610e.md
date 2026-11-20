
The answer is that Java automatically converts primitive values to string values whenever you use a primitive value in a concatenation.

![](img/a7a3ea72276c112c1453bb006c12f3e8_102_0.png)

You can explicitly convert a primitive value to a string by using the toString method of the primitive type's wrapper class. To convert the int variable x to a string, for example, you use this statement:

```
String s = Integer.toString(x);
```

In the next chapter, you discover how to use a special class called the Number Format class to convert primitive types to strings while applying various types of formatting to the value, such as adding commas, dollar signs, or percentage marks.

## Converting strings to primitives

Converting a primitive value to a string value is pretty easy. Going the other way — converting a string value to a primitive — is a little more complex, because it doesn't always work. If a string contains the value 10, for example, you can easily convert it to an integer. But if the string contains thirty-two, you can't.

To convert a string to a primitive type, you use a parse method of the appropriate wrapper class, as listed in Table 2-4. To convert a string value to an integer, you use statements like this:

```
String s = "10";
int x = Integer.parseInt(s);
```

| Wrapper | parse Method | Example |
|---|---|---|
| Integer | parseInt(String) | int x = Integer.parseInt("100"); |
| Short | parseShort(String) | short x = Short.parseShort("100"); |
| Long | parseLong(String) | long x = Long.parseLong("100"); |
| Byte | parseByte(String) | byte x = Byte.parseByte("100"); |
| Float | parseFloat(String) | float x = Float.parseFloat("19.95"); |
| Double | parseDouble(String) | double x = Double.parseDouble("19.95"); |
| Character | (none) | |
| Boolean | parseBoolean(String) | boolean x = Boolean.parseBoolean("true"); |

You have no real reason to do this, of course, but as you see later in this chapter, you can use the parse methods to convert string values entered by the user to primitive types. That way, you can write programs that let the user enter numeric data via the console window.

Note that you don't need a parse method to convert a String to a Character. If you need to do that, you can find out how in Book IV, Chapter 1.

## Converting and Casting Numeric Data

From time to time, you need to convert numeric data of one type to another. You may need to convert a double value to an integer, or vice versa. Some conversions can be done automatically; others are done using a technique called casting. I describe automatic type conversions and casting in the following sections.

### Automatic conversions

Java can automatically convert some primitive types to others and do so whenever necessary. Figure 2-1 shows which conversions Java allows. Note that the conversions shown with dotted arrows in the figure may cause some of the value’s precision to be lost. An int can be converted to a float, for example, but large int values won’t be converted exactly because int values can have more digits than can be represented by the float type.

![](img/a7a3ea72276c112c1453bb006c12f3e8_104_0.png)

Whenever you perform a mathematical operation on two values that aren't of the same type, Java automatically converts one of them to the type of the other. Here are the rules Java follows when doing this conversion:

- If one of the values is a double, the other value is converted to a double.
- If neither is a double but one is a float, the other is converted to a float.
- If neither is a double nor a float but one is a long, the other is converted to a long.
- If all else fails, both values are converted to int.

### Type casting

Casting is similar to conversion but isn't done automatically. You use casting to perform a conversion that is not shown in Figure 2-1. If you want to convert a double to an int, for example, you must use casting.

**WARNING!** When you use casting, you run the risk of losing information. A double can hold larger numbers than an int, for example. In addition, an int can't hold the fractional part of a double. As a result, if you cast a double to an int, you run the risk of losing data or accuracy, so 3.1415 becomes 3, for example

To cast a primitive value from one type to another, you use a cast operator, which is simply the name of a primitive type in parentheses placed before the value you want to cast. For example:

```
double pi = 3.1314;
int iPi;
iPi = (int) pi;
```

Note that the fractional part of a double is simply discarded when cast to an integer; it isn't rounded. For example:

```
double price = 9.99;
int iPrice = (int) price;
```

Here iPrice is assigned the value 9. If you want to round the double value when you convert it, use the round method of the Math class, as I show you in the next chapter.

## Thinking Inside the Box

Beginning with version 1.5, the Java language supports boxing and unboxing. Boxing occurs when Java converts a primitive value to its corresponding wrapped object, and unboxing occurs when Java goes the other way (converts from a wrapped object to the corresponding primitive value). Here's an example:

```
Integer wrap = 10;
System.out.println(wrap);
int prim = wrap;
System.out.println(prim);
```

The output of this code is 10 followed by another 10. In the first line, you assign a primitive value of 10 to the wrapper object named wrap. Believe it or not, Java does a lot of work to put the little number 10 into a handsome Integer wrapper. In the third line of code, Java turns the big wrapped wrap object back into a primitive (because the variable prim is of type int). Again, Java does some work behind the scenes.

Think of boxing and unboxing as nicknames for wrapping and unwrapping. The bottom line is, Java can wrap and unwrap values automatically. That's very handy.

## Understanding Scope

The scope of a variable refers to which parts of a class the variable exists in. In the simplest terms, every variable exists only within the block in which the variable is declared, as well as any blocks that are contained within that block. That’s why class and instance variables, which are declared in the class body, can be accessed by any methods defined by the class, but local variables defined within a method can be accessed only by the method in which they are defined.

![](img/a7a3ea72276c112c1453bb006c12f3e8_106_0.png)

In Java, a block is marked by a matching pair of braces. Java has many kinds of blocks, including class bodies, method bodies, and block statements that belong to statements such as if or for statements. But in each case, a block marks the scope boundaries for the variables declared within it.

The program in Listing 2-1 can help clarify the scope of class and local variables.

### Listing 2-1: A Program That Demonstrates Scope for Class and Local Variables

```
public class ScopeApp
{
    static int x;

    public static void main(String[] args)
    {
        x = 5;
        System.out.println("main: x = " + x);
        myMethod();
    }

    public static void myMethod()
    {
        int y;
        y = 10;
        if (y == x + 5)
        {
            int z;
            z = 15;
            System.out.println("myMethod: z = " + z);
        }
        System.out.println("myMethod: x = " + x);
        System.out.println("myMethod: y = " + y);
    }
}
```

The following paragraphs explain the scope of each of the variables used in this class:

- The variable x is a class variable. Its scope begins in line 2 and ends in line 27. As a result, both the main method and the myMethod method can access it.
- The variable y is a local variable that's initialized in line 16. As a result, its scope begins in line 16 and ends in line 25, which marks the end of the body of the myMethod method.
- The variable z is a local variable that's declared and initialized in the statement block that belongs to the if statement in line 17.
- The scope of variable z begins when the variable is initialized in line 20 and ends when the statement block ends in line 22.

When you run this program, you'll get the following output:

```
main: x = 5
myMethod: z = 15
myMethod: x = 5
myMethod: y = 10
```

Strictly speaking, the scope of a local variable begins when the variable is initialized and ends when the block that contains the variable's declaration ends. By contrast, the scope for a class or instance variable is the entire class in which the variable is declared. That means you can use a class or instance variable in a method that physically appears before the variable is declared, but you can't use a local variable before it's declared.

## Shadowing Variables

A shadowed variable is a variable that would otherwise be accessible but is temporarily made unavailable because a variable with the same name has been declared in a more immediate scope. That's a mouthful, but the example in Listing 2-2 makes the concept clear. Here a class variable named x is declared. Then, in the main method, a local variable with the same name is declared.
