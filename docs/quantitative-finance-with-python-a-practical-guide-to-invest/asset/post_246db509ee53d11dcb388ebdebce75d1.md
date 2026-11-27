
other objects or other coders. This is a desirable quality as it means that the logic for each class is contained to within the class. That way, when the logic for a class needs to be modified, the coder knows that the single point to update will be within the class, rather than having to trace all dependencies. Abstraction of the logic from users of a class or function also enables other coders to leverage and benefit from a class without fully having to understand the details. Instead, they must only know how to interact with the class.

Inheritance and polymorphism are also critical benefits to object-oriented programming because they enable us to make class hierarchies that can be used flexibly and interchangeably. In part inheritance enables us to create code, and by extension functionality, shared by many similar classes but also to differentiate and override certain functionality. Polymorphism then enables us to dynamically choose among the class hierarchy at run-time, enabling our code to be completely generic. Inheritance and polymorphism are both foundational concepts, and are discussed further in sections 5.6.9 and 5.6.10, respectively.

## 5.6.2 Classes in Python

Classes in Python provide us a way to define complex user-defined data types. These data types can contain within them a variety of embedded functionality and components. For example, they often contain certain properties or attributes which help us define the structure of our data type. These attributes can be thought of as variables that are internal to a particular class. As coders we may decide we want these attributes to be accessible to the outside world, or we may decide that the attributes should only be visible within the class. Classes can also define functions, or methods, that act on themselves or other classes. Just like with attributes, we may prefer these functions be restricted from being called from outside the class, or we may want these functions be available to users of the class.

In Python, classes are defined using the class keyword. Classes must have at least one constructor, which is called when the class is initialized and may also contain any arbitrary number of attributes and class methods.

```
class Position:
    def __init__(self):
        self.shares = 0
        self.price = 0
```

We can see in the first line we are declaring a class called Position which subsequently has a single constructor defined. Notice that the constructor takes self as a parameter. This signifies the current instance of the current object, and is passed to all constructors, class methods, operators and destructors. Constructors, as well as other class components, are described in more detail in the next few sections.

Programming via the lens of classes instead of via the lens of functions is a paradigm shift that often requires considerable upfront investment to design properly. While the actual classes that we are creating during a project vary greatly depending on the application, there are certain classes that tend to be at the heart of many quant finance applications. In particular, a few examples that come up frequently are:

- A stochastic process class that enables us to model the behavior of asset prices while switching between different SDEs.
- An option payoff class that enables us to switch between various vanilla and exotic option payoff structures.
- An instrument class that defines the various attributes of an instrument, such as a stock, bond or option
- A back-test class that enables us to take a series of signals and historical return data and generate a set of standardized summary metrics.

## 5.6.3 Constructors

A constructor is a piece of code that runs when an object is **initialized**. Constructors are often used to assign values to the member data, or attributes, in a given class, and may also contain additional logic. As an example, if we are working with a class that defines a Position, we may have a constructor that defines different types of positions, such as stocks, bonds and options, depending on the parameters passed to the constructor. In this case, some of the logic for setting the underlying member data might be dependent on some conditional logic based on the type of position that it is⁵.

Defining a constructor in Python is accomplished by creating a function with a certain name, `__init__` and a conforming signature. A constructor must take at least one parameter, `self`, which corresponds to the current instance of the object being created. An arbitrary number of additional parameters can be passed to the constructor as well. Following our position example, a string for instrument type, and numeric values for shares/contracts and price would be natural constructor parameters.

The following piece of code would be an example of a constructor for a Position class that takes no parameters:

```python
class Position:
    def __init__(self):
        print("initializing position")
```

We can see that the constructor was defined by creating a function with a single parameter with the correct name. This type of constructor, which requires no additional arguments, is referred to as a **default constructor**. Constructors are called when a new instance of an object is created. For example, the Position class constructor above would be called when the following code is executed:

```python
pos = Position()
```

This would then create an instance of our user-defined Position class named pos.

For each class, we may choose to define multiple constructors⁹. We can also choose to provide default values for some or all of the parameters in the constructor. For example, consider the following updated position class constructor which takes two additional arguments, shrs and px, both of which have default values:

```
class Position:
    def __init__(self, shrs=0, px=0):
        self.shares = shrs
        self.price = px
```

This constructor could then be called without passing any arguments, or could be called with the additional shares and price arguments specified, as in the following example:

```
pos = Position()
pos2 = Position(100, 100)
```

The result of this code would be two position objects, one with shares and price set to zero, and another with shares and prices set to 100.

## 5.6.4 Destructors

Just as we are able to define code that is executed each time an instance of an object is initialized, we are also able to define code that executes every time an object gets destroyed. We can use destructors to make sure that file or database connections are released when an object is destroyed, for example. Destructors are a critical component of some programming languages, such as C++, as they are required to make sure memory is released when objects go out of scope, however in Python this process is handled via automatic garbage collection making destructors less commonly overridden and less important.

As was the case with constructors, in Python destructors are implemented by defining a function with a certain signature. In particular, destructors in Python are specified using the name __del__ and must also take a single parameter self. Remember that this self-parameter refers to the current instance of the class being destroyed.

The following code shows what a destructor for a Position class might look like:

```
class Position:
    def __init__(self, shrs=0, px=0):
        self.shares = shrs
        self.price = px

    def __del__(self):
        print("destroying object")
```

We can see that in this simple example we are only using the destructor to notify us that the object has been destroyed, by printing a message, but in practice would generally want to include some additional functionality in the body of the destructor.

Destructors are called when objects are deleted. This might happen automatically, when an object goes out-of-scope, or might happen if an object is deleted explicitly using the del command.

## 5.6.5 Class Attributes

A key feature of object-oriented design is the ability to build classes that store their own data. This data for a class is referred to as a set of attributes, or member data, and is essentially a set of variables that are stored within, and are specific to, an instance of a class. These attributes may have simple built-in types or be other user-defined complex types. They may be simple string or numeric data types, or may be other classes themselves, such as a Data Frame, or the Position object defined in the previous section. Attributes may also be classes that rely on an inheritance framework, and as a result we may choose to store base or derived classes as attributes in a given class.

Attributes are referenced within a class by using the self keyword. For example, an attribute named attribute1 would be referenced using the syntax self.attribute1. In Python attributes must be defined in the body of a classes constructor. Continuing with our Position example defined in the previous section, we create a Position class with two attributes, shares and price:

```
class Position:
    def __init__(self, shrs=0, px=0):
        self.shares = shrs
        self.price = px

pos = Position(100, 100)
s = pos.shares
pos.shares = 200
```

As we can see, these attributes are accessible for us to read and write after the class has been created. In particular, in the constructor for this Position class we created two attributes. By default these attributes will be public, meaning they are available from outside a given class. As a result, once we have initialized an instance of the Python class, we can then read and write the attribute values using the syntax instanceName.attributeName.

## 5.6.6 Class Methods

In addition to defining attributes in our classes we may want to define a set of actions, or functions for the class. We would accomplish this by creating class methods, which are functions that operate on a particular class instance. The actions within these functions could be defined to modify the attributes safely. They could also be defined to perform calculations within a class.

Class methods are defined in Python similarly to defining an isolated function10. The key differences are that class methods are defined within a given class and that
