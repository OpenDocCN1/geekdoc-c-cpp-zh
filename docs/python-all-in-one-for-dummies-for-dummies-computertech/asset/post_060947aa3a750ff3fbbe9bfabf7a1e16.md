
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

Replace methodname with whatever name you want to give your method. Leave the cls as-is because that’s a reference to the class as a whole (because the @classmethod decorator defined it as such behind-the-scenes). After the cls, you can have commas and the names of parameters that you want to pass to the method, just as you can with regular instance methods.

For example, suppose you want to define a method that sets the number of free days just before you start creating objects, so all objects get that same free_days amount. The code below accomplishes that by first defining a class variable named free_days that has a given default value of zero (the default value can be anything).

Further down in the class is this class method:

```
# Class methods follow @classmethods and use cls rather than self.
@classmethod
def setfreedays(cls, days):
    cls.free_days = days
```

This code tells Python that when someone calls the setfreedays() method on this class, it should set the value of cls.free_days (the free_days class variable for this class) to whatever number of days they passed in. Figure 6-11 shows a complete example in a Jupyter cell (which you can certainly type in and try for yourself), and the results of running that code.

```
import datetime as dt

# define a new class named Member.
class Member:

    # class member of free days.
    free_days = 365

    def __init__(self, firstname, fullname):
        self.firstname = firstname
        self.fullname = fullname
        self.date_joined = dt.date.today()

    # self.free_expires = dt.date.today() + dt.timedelta(days = Member.free_days)

    # class methods follow @classmethod decorator and refer to cls rather than self.
    @classmethod
    def setfreedays(cls, days):
        cls.free_days += days
```

FIGURE 6-11: The setfreedays() method is a class method in this class.

So let's see what happens when you run this code. This line:

```
Member.setfreedays(30)
```

... tells Python to call the setfreedays() method of the Python class and to pass to it the number 30. So, inside the class, the free_days = 0 variable receives a new value of 30, overriding the original 0.

It's easy to forget that upper- and lowercase letters matter a lot in Python, especially since it seems you're using lowercase 99.9 percent of the time. But as a rule, class names start with an initial cap, so any call to the class name must also start with an initial cap.

Next, the code creates a member named wilbur, and then prints the values of his date_joined and free_expires attributes:

```
wilbur = Member('wolongren', 'Wilbur Blongren')
print(wilbur.date_joined)
print(wilbur.free_expires)
```

The exact output of this depends on the date of the day when you run this code. But the first date should be today's date, whereas the free_expires date should be 30 days later (or whatever number of days you specified in the Member.setfreedays(30) line).

### Using static methods

Just when you thought you may finally be done learning about classes, it turns out there is another kind of method you can create in a Python class. It's called a static method and it starts with this decorator: @staticmethod.

So at least that part is easy. What makes a static method different from instance and class methods is that a static method doesn't relate specifically to an instance of an object, or even to the class as a whole. It really is a generic function, and really the only reason to define it as part of a class would be that you wanted to use that same name elsewhere for something else in your code. In other words, it’s strictly an organizational thing to keep together code that goes together so it’s easy to find when you’re looking through your code to change or embellish things.

Anyway, underneath that @staticmethod line you define your static method the same as any other method, but you don’t use self and you don’t use cls. Because a static method isn’t strictly tied to a class or object, except to the extent you want to keep it there for organizing your code. Here’s an example:

```
@staticmethod
def currenttime():
    now = dt.datetime.now()
    return f"{now:%Y-%m-%d}"
```

So we have a method called currenttime() that isn’t expecting any data to be passed in, and doesn’t even care about that object you’re working with, or even the class; it just gets the current datetime using now = dt.datetime.now() and then returns that information in a nice 12:00 PM type format.

Figure 6-12 shows a complete example in which you can see the static method properly indented and typed near the end of the class. When code outside the class calls Member.currenttime(), it dutifully returns whatever the time is at the moment, even without your saying anything about a specific object from that class.

```
import datetime as dt
# Define a class named Member for making member objects.
class Member:
    """ This is a class variable that's the same for all instances.
    free_days = 0
    ...
    # Create a new object from constructor and firstname values.
    # Define properties and assign default values.
    self.firstname = dt.date.today()
    self.free_days = dt.date.today() > dt.timedelta(member.free_days)
    ...
    # Class methods follow classmethods and use cls rather than self.
    def setfreedays(cls, days):
        cls.free_days = days
    ...
    @staticmethod
    def currenttime():
        now = dt.datetime.now()
        return f"{now:%Y-%m-%d}"
    # Class definition ends at last indented line
    # Try out the new static method (no object required):
    print(Member.currenttime())
    03:24 PM
```

FIGURE 6-12: The Member class now has a static method named currenttime().

People who are really into object-oriented programming live to talk about class inheritance and subclasses and so on, stuff that means little or nothing to the average Joe or Josephine on the street. Still, what they’re talking about as a Python concept is actually something you see in real life all the time.

As mentioned earlier, if we consider dog DNA to be a kind of “factory” or Python class, we can lump all dogs together as members of a class of animals we call dogs. Even though each dog is unique, all dogs are still dogs because they are members of the class we call dogs, and we can illustrate that, as in Figure 6-13.

![](img/dcee1ad8be3cf272156328b546ca6285_251_0.png)

FIGURE 6-13: Dogs as “objects” of the class dogs.

So each dog is unique (although no other dog is as good as yours), but what makes dogs similar to each other are the characteristics that they inherit from the class of dogs.

The notions of class and class inheritance that Python and other object-oriented languages offer didn’t materialize out of the clear blue sky just to make it harder and more annoying to learn this stuff. Much of the world’s information can best be stored, categorized, and understood by using classes and subclasses and subclasses, on down to individuals.

For example, you may have noticed that there are other dog-like creatures roaming the planet (although they’re probably not the kind you’d like to keep around the house as pets). Wolves, coyotes, and jackals come to mind. They are similar to dogs in that they all inherit their dogginess from a higher level class we could call canines, as shown in Figure 6-14.

Using our dog analogy, we certainly don’t need to stop at canines on the way up. We can put mammals above that, because all canines are mammals. We can put animals above that, because all mammals are animals. And we can put living things above that, because all animals are living things. So basically all the things
