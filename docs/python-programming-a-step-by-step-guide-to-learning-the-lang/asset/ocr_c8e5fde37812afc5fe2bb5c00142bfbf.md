# 10.2.2 Instance Variable

In Python, an instance variable is a variable that is unique to each instance (object) of a class. It is a variable that is defined within the class, but inside a method, usually the `__init__()` method, which gets called when a new object is created. Each instance of the class has its own set of instance variables.

Instance variables are used to store data that is specific to each instance of the class, such as the name or age of a person. Instance variables are accessed using the self keyword, which refers to the instance of the class.

# Code 10.5 Illustration of class with instance variables

```
```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
    def say_hello(self):
        print(f"Hello, my name is {self.name} and I'm {self.age} years old.")
```
```

In this example, name and age are instance variables that are initialized with the values passed in as arguments to the `__init__()` method. The `say_hello()` method uses these instance variables to print out a message.

To create objects from this class and access the instance variables, you would do the following:

# Code 10.6 Illustration of class with instance variables

```
```python
person1 = Person("Alice", 30)
person2 = Person("Bob", 25)
person1.say_hello() # Output: Hello, my name is Alice and I'm 30 years old.
person2.say_hello() # Output: Hello, my name is Bob and I'm 25 years old.
```
```

In this example, person1 and person2 are two different instances of the Person class, and they each have their own set of instance variables name and age. The say_hello() method prints out the values of these instance variables for the given object.