# # Getters, setters and logic

Once you've created an instance of a class, and have an object to play with, you can set the attributes inside it in your main code easily – e.g. `first_number = 9000`. But sometimes it's useful if the class can perform some checks on values before assigning them to attributes. In this way, the class can ensure that only valid data is being sent to it, making the class (and thereby instances of it) more robust and reliable.

Here's an example of a simple class called MyClass that has one attribute, a numerical variable called 'num'. Via the `__init__` method we create a 'num' attribute with the value passed to it when an instance is created, but then with `@property` and `@num.setter` we create methods that are activated when the main code `gets` and `sets` the value of 'num' respectively:

# ## LISTING 117:

```
class MyClass:
    def __init__(self, num_passed):
        # Create 'num' attribute and set its value
        self.num = num_passed

    @property
    def num(self):
        # Method called whenever the program gets the value of 'num'
        print("Getting number...")
        return self.__num

    @num.setter
    def num(self, num_passed):
        # Method called whenever the program sets the value of 'num'
        print("Setting number...")
        if num_passed > 1000:
            print("Rounding to 1000")
            self.__num = 1000
        else:
            self.__num = num_passed

x = MyClass(123)
print(x.num)
x.num = 9000
print(x.num)
```

Lines 1 to 3 should be familiar by now, and provide each object that is instantiated from the class with an attribute called 'num'. So far, so good... but something special

happens here! Every time the 'num' attribute gets a new value, including when it is created during `__init__`, the method underneath `@num.setter` is called automatically.

This means we can introduce some logic into the method to alter the value if required, before it is applied to 'num' – in our case, rounding down if the original passed value is greater than 1000. But why are we setting 'self.__num' (with two underscores) here instead of just 'self.num' itself? Well, trying to set 'num' inside its own setter would result in an infinite loop, with the setter method being called forever! So instead we use a private variable with two underscores, those underscores showing that it should only be used inside the class and not accessed from elsewhere.

The best way to understand how this works is to consider the code flow: when the object is created on line 19, execution jumps to line 2, with '123' as the number being passed. On line 3, when we try to set 'num', execution jumps to line 11, again with '123' being passed. From here, we set up a private variable called '__num', which is used to store the raw contents of 'num', and we perform some logic to round down the number if it's bigger than 1000.

Once the setter has finished, execution continues in the main code block underneath, on line 20. By accessing 'x.num', which is the 'num' attribute of our 'x' object, we trigger the getter, which starts on line 6. This returns the

![](bbox=[0.5, 0.62, 0.93, 0.92])