As with class variables, you don’t need the self keyword with class methods, because that keyword always refers to the specific object being created at the moment, not to all objects created by the class. So for starters, if you want a method to do something to the class as a whole, don’t use def name(self) because the self immediately ties the method to one object.

It would be nice if all you had to do to create class methods is exclude the word self, but unfortunately it doesn’t work that way. To define a class method, you first need to type this into your code:

```
@classmethod
```

The @ at the start of this defines it as a decorator — yep, yet another buzzword to add to your ever-growing list of nerd-o-rama buzzwords. A decorator is generally something that alters or extends the functionality of that to which it is applied.

Underneath that line, define your class method using this syntax:

```
def methodname(cls, x):
```

Replace methodname with whatever name you want to give you method. Leave the cls as-is because that’s a reference to the class as a whole (because the @classmethod decorator defined it as such behind-the-scenes). After the cls, you can have commas and the names of parameters that you want to pass to the method, just as you can with regular instance methods.

For example, suppose you want to define a method that sets the number of free days just before you start creating objects, so all objects get that same free_days amount. The code below accomplishes that by first defining a class variable named free_days that has a given default value of zero (the default value can be anything).

Further down in the class is this class method:

```
# Class methods follow @classmethods and use cls rather then self.
@classmethod
def setfreedays(cls, days):
    cls.free_days = days
```

This code tells Python that when someone calls the setfreedays() method on this class, it should set the value of cls.free_days (the free_days class variable for this class) to whatever number of days they passed in. Figure 6-11 shows a complete example in a Jupyter cell (which you can certainly type in and try for yourself), and the results of running that code.