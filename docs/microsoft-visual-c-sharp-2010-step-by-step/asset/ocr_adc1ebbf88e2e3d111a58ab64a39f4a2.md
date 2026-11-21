what should the type of the variable myAnonymousObject be? The answer is that you don't know—that is the point of anonymous classes! However, this is not a problem if you declare myAnonymousObject as an implicitly typed variable by using the var keyword, like this:

```
var myAnonymousObject = new { Name = "John", Age = 44 };
```

Remember that the var keyword causes the compiler to create a variable of the same type as the expression used to initialize it. In this case, the type of the expression is whatever name the compiler happens to generate for the anonymous class.

You can access the fields in the object by using the familiar dot notation, like this:

```
Console.WriteLine("Name: {0} Age: {1}", myAnonymousObject.Name, myAnonymousObject.Age);
```

You can even create other instances of the same anonymous class but with different values:

```
var anotherAnonymousObject = new { Name = "Diana", Age = 45 };
```

The C# compiler uses the names, types, and order of the fields to determine whether two instances of an anonymous class have the same type. In this case, variables myAnonymousObject and anotherAnonymousObject have the same number of fields, with the same name and type, in the same order, so both variables are instances of the same anonymous class. This means that you can perform assignment statements such as this:

```
anotherAnonymousObject = myAnonymousObject;
```

> Note Be warned that this assignment statement might not accomplish what you expect. You'll learn more about assigning object variables in Chapter 8.

There are quite a lot of restrictions on the contents of an anonymous class. Anonymous classes can contain only public fields, the fields must all be initialized, they cannot be static, and you cannot specify any methods.

In this chapter, you saw how to define new classes. You learned that by default the fields and methods of a class are private and inaccessible to code outside of the class, but that you can use the public keyword to expose fields and methods to the outside world. You saw how to use the new keyword to create a new instance of a class, and how to define constructors that can initialize class instances. Finally, you saw how to implement static fields and methods to provide data and operations that are independent of any specific instance of a class.

+   - If you want to continue to the next chapter
+     Keep Visual Studio 2010 running, and turn to Chapter 8.
+   - If you want to exit Visual Studio 2010 now
+     On the File menu, click Exit. If you see a Save dialog box, click Yes and save the project.