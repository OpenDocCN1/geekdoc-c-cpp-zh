In this example, we define a class called Dog with a constructor __init__ that takes two parameters name and breed. We then create an instance of the Dog class by calling Dog("Rufus", "Labrador"). This creates a new object dog and initializes its name and breed attributes.

# Code 10.3 access the attributes of an object using dot notation

```
print(dog.name) # Outputs: "Rufus"
print(dog.breed) # Outputs: "Labrador"
```

You can also call the methods of an object in the same way:

```
dog.bark() # Outputs: "Woof!"
```

This is just a simple example of how you can create objects in Python. You can define more complex classes with multiple attributes, methods, and inheritance to model real-world objects and their behavior.

# 10.2.1 Class Variable

In Python, a class variable is a variable that is shared by all instances (objects) of a class. It is a variable that is defined within the class, but outside of any methods. Class variables are accessed using the class name, rather than an instance of the class.

Class variables are useful for storing data that is common to all instances of a class, such as a default value or a constant. They can be modified by any instance of the class, but the changes will be visible to all instances of the class.

# Code 10.4 Illustration of class variable

```
class MyClass:
    class_variable = 0

    def __init__(self, instance_variable):
        self.instance_variable = instance_variable
        MyClass.class_variable += 1

    def print_variables(self):
        print(f"Instance variable: {self.instance_variable}")
        print(f"Class variable: {MyClass.class_variable}")
```