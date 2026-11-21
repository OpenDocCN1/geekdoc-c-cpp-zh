Object class contains a constructor, a destructor, and four public instance methods, as summarized in Table 8-1.

| Method | Explanation |
|---|---|
| Equals() | Determines whether two Object instances are equal |
| GetHashCode() | Gets a unique code for each object; useful in certain sorting and data management tasks |
| GetType() | Returns the type, or class, of an object |
| ToString() | Returns a String that represents the object |

> NOTE The Object class contains other nonpublic and noninstance (static) methods in addition to the four methods listed in Table 8-1. The C# documentation provides more details on these methods.

# USING THE Object CLASS'S GetType() METHOD

The GetType() method returns an object's type, or class. For example, if you have created an Employee object named someWorker, then the following statement displays Employee:

```
Console.WriteLine(someWorker.GetType());
```

# USING THE Object CLASS'S ToString() METHOD

The Object class methods are not very useful as they stand. For example, when you use the Object class's ToString() method with an object you create, it simply returns a string that holds the name of the class, just as GetType() does. That is, if someWorker is an Employee, then the following statement displays Employee:

```
Console.WriteLine(someWorker.ToString());
```

When you create a class such as Employee, you should override the Object class's ToString() method with your own, more useful version—perhaps one that returns an Employee's ID number, name, or combination of the two. Of course, you could create a differently named method to do the same thing—perhaps GetEmployeeIdentification() or ConvertEmployeeToString(). However, by naming your class method ToString(), you make the class easier for others to understand and use. Programmers know the ToString() method works with every object; when they use it with your objects, you can provide a useful set of information. Additionally, many C# built-in classes use the ToString() method; if you have named your method conventionally, those classes will use your version because it is more helpful than the generic one.

> NOTE If an object's class is defined in a namespace, then GetType() returns the composed name of the namespace, a dot, and the class name.