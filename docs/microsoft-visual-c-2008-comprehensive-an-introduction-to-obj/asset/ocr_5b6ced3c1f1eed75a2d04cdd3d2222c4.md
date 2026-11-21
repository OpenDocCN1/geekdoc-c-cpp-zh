Additionally, you can declare a method to be **static** or **nonstatic**. If you use the keyword modifier `static`, you indicate that a method can be called without referring to an object. Instead, you refer to the class. If you do not indicate that a method is `static`, it is nostatic by default and can only be used in conjunction with an object. When you begin to create your own objects in Chapter 7, you will write many nostatic methods and your understanding of the use of these terms will become clearer. For now, all methods you create will be `static`.

> **NOTE** When a method's return type is void, C# programmers do not end the method with a return statement; instead, you can end a void method with the following statement that indicates nothing is returning: `return;`

Every method has a **return type**, indicating what kind of value the method will return to any other method that calls it. If a method does not return a value, its return type is **void**. A method's return type is known more succinctly as a **method's type**. Later in this chapter, you will create methods that return values; for now, the methods will be void methods.

> **NOTE** You have used a return value from the `ReadLine()` method when you have written a statement such as

```
InputString = Console.ReadLine();
```

Every method has a name that must be a legal C# identifier; that is, it must not contain spaces and must begin with a letter of the alphabet or an underscore.

Every method name is followed by a set of parentheses. Sometimes these parentheses contain parameters, but in the simplest methods, the parentheses are empty.

In summary, the first methods you write will be `public`, `static`, and void and will have empty parameter lists. Therefore, you can write the `WelcomeMessage()` method as it is shown in Figure 6-2. According to its declaration, it is `public` and `static`. It returns nothing, so its return type is `void`. Its identifier is `WelcomeMessage`, and it receives nothing, so its parentheses are empty. Its body, consisting of `WriteLine()` statements, appears within curly braces.

```
public static void WelcomeMessage()
{
    Console.WriteLine("Welcome");
    Console.WriteLine("It's a pleasure to serve you");
    Console.WriteLine("Enjoy the program");
}
```

Figure 6-2 The WelcomeMessage() method