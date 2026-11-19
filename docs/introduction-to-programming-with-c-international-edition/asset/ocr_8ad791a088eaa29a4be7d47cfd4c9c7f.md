For example, the following declaration creates an object named `circle2` by invoking the `Circle` class's constructor with a specified radius 5.5.

```
Circle circle2(5.5);
```

In OOP term, an object's member refers to its data fields and functions. Newly created objects are allocated in the memory. After an object is created, its data can be accessed and its functions invoked using the dot operator (.), also known as the object member access operator:

+   objectName.dataField references a data field in the object.

+   objectName.function(arguments) invokes a function on the object.

For example, `circle1.radius` references the radius in `circle1`, and `circle1.getArea()` invokes the `getArea` function on `circle1`. Functions are invoked as operations on objects.

The data field `radius` is referred to as an instance member variable or simply instance variable, because it is dependent on a specific instance. For the same reason, the function `getArea` is referred to as an instance member function or instance function, because you can invoke it only on a specific instance. The object on which an instance function is invoked is called a calling object.

> **Note**
> When you define a custom class, capitalize the first letter of each word in a class name—for example, the class names `Circle`, `Rectangle`, and `Desk`. The class names in the C++ library are named in lowercase. The objects are named like variables.

The following points on classes and objects are worth noting:

+   You can use primitive data types to define variables. You can also use class names to declare object names. In this sense, a class is also a data type.

+   In C++, you can use the assignment operator = to copy the contents from one object to the other. By default, each data field of one object is copied to its counterpart in the other object. For example,

```
circle2 = circle1;
```

copies the radius in `circle1` to `circle2`. After the copy, `circle1` and `circle2` are still two different objects but have the same radius.

+   Object names are like array names. Once an object name is declared, it represents an object. It cannot be reassigned to represent another object. In this sense, an object name is a constant, though the contents of the object may change. Memberwise copy can change an object's contents but not its name.

+   An object contains data and may invoke functions. This may lead you to think that an object is quite large. It isn't, though. Data are physically stored in an object, but functions are not. Since functions are shared by all objects of the same class, the compiler creates just one copy for sharing. You can find out the actual size of an object using the `sizeof` function. For example, the following code displays the size of objects `circle1` and `circle2`. Their size is 8, since the data field `radius` is `double`, which takes 8 bytes.

```
Circle circle1;
Circle circle2(5.0);
cout << sizeof(circle1) << endl;
cout << sizeof(circle2) << endl;
```