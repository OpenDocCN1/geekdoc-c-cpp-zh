other objects or other coders. This is a desirable quality as it means that the logic for each class is contained to within the class. That way, when the logic for a class needs to be modified, the coder knows that the single point to update will be within the class, rather than having to trace all dependencies. Abstraction of the logic from users of a class or function also enables other coders to leverage and benefit from a class without fully having to understand the details. Instead, they must only know how to interact with the class.

Inheritance and polymorphism are also critical benefits to object-oriented programming because they enable us to make class hierarchies that can be used flexibly and interchangeably. In part inheritance enables us to create code, and by extension functionality, shared by many similar classes but also to differentiate and override certain functionality. Polymorphism then enables us to dynamically choose among the class hierarchy at run-time, enabling our code to be completely generic. Inheritance and polymorphism are both foundational concepts, and are discussed further in sections 5.6.9 and 5.6.10, respectively.

# 5.6.2 Classes in Python

Classes in Python provide us a way to define complex user-defined data types. These data types can contain within them a variety of embedded functionality and components. For example, they often contain certain properties or attributes which help us define the structure of our data type. These attributes can be thought of as variables that are internal to a particular class. As coders we may decide we want these attributes to be accessible to the outside world, or we may decide that the attributes should only be visible within the class. Classes can also define functions, or methods, that act on themselves or other classes. Just like with attributes, we may prefer these functions be restricted from being called from outside the class, or we may want these functions be available to users of the class.

In Python, classes are defined using the class keyword. Classes must have at least one constructor, which is called when the class is initialized and may also contain any arbitrary number of attributes and class methods.

```
1 class Position:
2     def __init__(self):
3         self.shares = 0
4         self.price = 0
```

We can see in the first line we are declaring a class called Position which subsequently has a single constructor defined. Notice that the constructor takes self as a parameter. This signifies the current instance of the current object, and is passed to all constructors, class methods, operators and destructors. Constructors, as well as other class components, are described in more detail in the next few sections.

Programming via the lens of classes instead of via the lens of functions is a paradigm shift that often requires considerable upfront investment to design properly. While the actual classes that we are creating during a project vary greatly depending on the application, there are certain classes that tend to be at the heart of many