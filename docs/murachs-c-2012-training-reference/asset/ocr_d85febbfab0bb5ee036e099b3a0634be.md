# A file with two classes coded one after the other

```
public class Class1
{
    // Body of Class1
}

public class Class2
{
    // Body of Class2
}
```

# A file with nested classes

```
public class OuterClass
{
    InnerClass ic = new InnerClass(); // code that uses the inner class
    // Body of OuterClass

    public class InnerClass
    { // Body of InnerClass
    }
}
```

# Description

+   - When two classes are closely related, it sometimes makes sense to code them in the same file, especially if the classes are relatively small. That way, the project consists of fewer files.
+   - One way to code two classes in a single file is to code them one after the other as shown in the first example above.
+   - Another way to code two classes in a single file is to nest one class within the other as shown in the second example above. This is useful when one class is used only within the context of another class.
+   - To refer to a nested class from another class, you must qualify it with the name of the class it's nested within like this:
+     OuterClass.InnerClass