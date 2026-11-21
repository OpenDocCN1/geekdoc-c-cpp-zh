
## A class that uses constraints

```
generic <typename T> where T : ref class, IComparable<T>
public ref class CustomList
{
    private: List<T>^ list;
    public: CustomList() { list = gcnew List<T>(); }
    // an Add method that keeps the list sorted
    public: void Add(T item)
    {
        if (list->Count == 0)
            list->Add(item);
        else
        {
            for (int i = 0; i < list->Count; i++)
            {
                T currentItem = list[i];
                T nextItem = safe_cast<T>(safe_cast<Object^>(nullptr));
                if (i < list->Count - 1)
                {
                    nextItem = list[i + 1];
                }
                int currentCompare = currentItem->CompareTo(item);
                if (nextItem == nullptr)
                {
                    if (currentCompare >= 0)
                    {
                        list->Insert(i, item); // insert before current item
                        break;
                    }
                }
                ...
                ...
            }
        }
    }
}
```

## Keywords that can be used to define constraints

| Keyword | Description |
| :--- | :--- |
| ref class | The type argument must be a reference type. |
| value class | The type argument must be a value type. |
| gcnew() | The type argument must have a default constructor. |

## Another class that uses constraints

```
generic <typename T> where T : Product, IComparable<T>, gcnew()
public ref class ProductList
```

## Description

- When you define a generic class, you can use constraints to restrict the data types that your generic class accepts.

## Perspective

In this chapter, you learned how to work with interfaces. Depending on the type of programming that you're doing, you may or may not need to define your own interfaces. However, understanding interfaces is critical to working with the .NET Framework and to using an object-oriented language like C++.

You also learned how to define classes that use generics. This allows you to create collection classes that can accept any data type and still be type-safe. Again, depending on the type of programming that you're doing, you may never need to create these types of custom collection classes. However, understanding generics helps you understand the inner workings of the generic collection classes of the .NET Framework.

Now that you've completed this chapter, you have all of the critical skills you need for developing object-oriented programs. In the next chapter, though, you'll learn some new skills for documenting and organizing these classes. This will make it easier for you to share the classes that you develop with other programmers.

## Terms

- interface
- implement an interface
- shallow copy
- deep copy
- generics
- constraint

## Exercise 15-1 Implement the ICloneable interface

In this exercise, you'll create an application that includes a Customer class that implements the ICloneable interface. This application creates a List<> that contains clones of a pre-defined Customer object and displays the cloned customers in a list box as shown below. To make this application easier to develop, we'll give you the starting form and classes.

### The design of the Clone Customer form

![](img/d01353d46586237b3644ce924377c2d1_474_0.png)

### Development procedure

- 1. Open the application in the C:\C++ 2008\Chapter 15\CloneCustomer directory.
- 2. Display the code for the form, and notice that the Load event handler creates a Customer object, stores it in a variable named customer, and displays the customer in the label at the top of the form.
- 3. Modify the Customer class so it implements the ICloneable interface.
- 4. Add an event handler for the Click event of the Clone button. This event handler should use the methods in the Validator class to check the value in the Copies text box to be sure it's present and also an integer. Then, it should create a List<> object that contains the required number of clones of the Customer object. Finally, it should display the cloned customers in the list box.
- 5. Run the application and test it to make sure it works properly.

## How to organize and document your classes

In the last four chapters, you learned how to develop object-oriented programs that use classes. Now, you'll learn how to organize and document your classes, and you'll learn how to store your classes in class libraries. This makes it easier for other programmers to use your classes.

- How to organize your classes .................... 460
- How to code multiple classes in a single file ............ 460
- How to work with namespaces .................... 462
- How to document your classes .................... 464
- How to add documentation to a class .................... 464
- How to view the class documentation .................... 466
- How to create and use class libraries .................... 468
- How class libraries work .................... 468
- How to create a class library project .................... 470
- How to add a reference to a class library .................... 472
- How to use classes in a class library .................... 472
- Perspective.................... 474

### How to organize your classes

In this topic, you'll learn how to organize applications that use multiple classes by coding more than one class per file and by working with namespaces.

### How to code multiple classes in a single file

In most cases, you'll code each class that's required by an application in a separate file. If two or more classes are closely related, however, you might want to consider storing them in the same file. Figure 16-1 shows two ways you can do that.

First, you can simply code the class declarations one after the other as shown in the first example. The advantage of doing that is that it makes it easier to manage the files that make up the application. If the classes are large, however, you should place them in separate files even if they are closely related. Otherwise, it may be difficult to locate the code for a specific class.

You can also code two or more classes in a single file by nesting one class within another class. Nested classes are useful when one class only makes sense within the context of the other class. The second example in this figure illustrates how to nest two classes. Here, the class named InnerClass is nested within a class named OuterClass. Note that the inner class must be defined before it's referred to in the outer class.

If you want to refer to the inner class from a class other than the outer class, you have to qualify it with the name of the outer class like this:

```
OuterClass::InnerClass^ ic = gcnew OuterClass::InnerClass();
```

However, you typically only need to refer to the inner class from the outer class, and you can do that without qualifying the name of the inner class.

### A file with two classes coded one after the other

```
public ref class Class1
{
    // Body of Class1
};

public ref class Class2
{
    // Body of Class2
};
```

### A file with nested classes

```
public ref class OuterClass
{
    public ref class InnerClass
    {
        // Body of InnerClass
    };

    // Body of OuterClass
    .
    .
    static InnerClass^ ic = gcnew InnerClass();
    .
    .
};
```

### Description

- When two classes are closely related, it sometimes makes sense to code them in the same file, especially if the classes are relatively small. That way, the project consists of fewer files.
- One way to code two classes in a single file is to code them one after the other as shown in the first example above.
- Another way to code two classes in a single file is to *nest* one class within the other as shown in the second example above. This is useful when one class is used only within the context of another class.
- If a class is nested within another class, the inner class must be defined before it can be used by the outer class.
- To refer to a nested class from another class, you must qualify it with the name of the class it's nested within like this:
  - OuterClass::InnerClass

Figure 16-1 How to code multiple classes in a single file
