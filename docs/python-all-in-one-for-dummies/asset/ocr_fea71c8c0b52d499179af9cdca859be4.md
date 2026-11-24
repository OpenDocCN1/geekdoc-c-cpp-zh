Replace *method_name* with the name you want to give your method. Leave the `cls` as is because it’s a reference to the class as a whole (because the `@classmethod` decorator defined it as such behind the scenes). After `cls`, you can have commas and the names of parameters that you want to pass to the method, just as you can with regular instance methods.

For example, suppose you want to define a method that sets the number of free days just before you start creating objects so that all objects get the same `free_days` amount. The following code accomplishes that task by first creating a class variable named `free_days`.

Further down in the class is this class method:

```
# Class methods follow @classmethod decorator
# and refer to cls rather than self.
@classmethod
def set_free_days(cls, days):
    cls.free_days = days
```

This code tells Python that when someone calls the `set_free_days()` method on this class, it should set the value of `cls.free_days` (the `free_days` class variable for this class) to whatever number of days were passed. Figure 6-11 shows a complete example in a Jupyter cell (which you can type and try for yourself), and the results of running that code.

![](bbox=[0.12, 0.54, 0.79, 0.76])