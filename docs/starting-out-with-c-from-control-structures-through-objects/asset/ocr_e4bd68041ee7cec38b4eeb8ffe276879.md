```
// Set the width and length for box2.
box2.setWidth( 500 );
box2.setLength( 1000 );
```

This code creates box1 and box2, which are two distinct objects. Each has its own width and length member variables, as illustrated in Figure 14-1.

# Figure 14-1

![](bbox=[0.3, 0.23, 0.7, 0.34])

When the getWidth member function is called, it returns the value stored in the calling object's width member variable. For example, the following statement displays 5 500.

```
cout << box1.getWidth() << " " << box2.getWidth() << endl;
```

In object-oriented programming, member variables such as the Rectangle class's width and length members are known as instance variables. They are called instance variables because each instance of the class has its own copies of the variables.

# Static Members

It is possible to create a member variable or member function that does not belong to any instance of a class. Such members are known as static member variables and static member functions. When a value is stored in a static member variable, it is not stored in an instance of the class. In fact, an instance of the class doesn't even have to exist in order for values to be stored in the class's static member variables. Likewise, static member functions do not operate on instance variables. Instead, they can operate only on static member variables. You can think of static member variables and static member functions as belonging to the class instead of to an instance of the class. In this section, we will take a closer look at static members. First we will examine static member variables.

# Static Member Variables

When a member variable is declared with the key word static, there will be only one copy of the member variable in memory, regardless of the number of instances of the class that might exist. A single copy of a class's static member variable is shared by all instances of the class. For example, the following Tree class uses a static member variable to keep count of the number of instances of the class that are created.

# Contents of Tree. h

```
1 // Tree class
2 class Tree
3 {
4 private:
5 static int objectCount; // Static member variable.
```