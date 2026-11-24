```
import datetime as dt

# Define a new class named Member.
class Member:
    # Default number of free days.
    free_days = 0

    """ Create a new member """
    def __init__(self, user_name, full_name):
        # Define properties and assign default values.
        self.date_joined = dt.date.today()
        self.free_expires = dt.date.today() + dt.timedelta(Member.free_days)

    @classmethod
    def add_free_days(cls, days):
        cls.free_days += days

    @staticmethod
    def current_time():
        now = dt.datetime.now()
        return f"{now:%Y-%m-%d %H:%M}"

# Class definition ends at last indented line.
# Try out the static method (no object required).
print(Member.current_time())
```

FIGURE 6-12: The Member class now has a static method named current_time().

# Understanding Class Inheritance

People who are into object-oriented programming live to talk about class inheritance and subclasses and so on, stuff that means little or nothing to the average Joe or Josephine on the street. Still, what they’re talking about as a Python concept is something you see in real life all the time.

As mentioned, if we consider dog DNA to be a kind of factory or Python class, we can lump all dogs together as members of a class of animals we call dogs. Even though each dog is unique, all dogs are still dogs because they are members of the class we call Dog, and we can illustrate that fact, as in Figure 6–13.

![](bbox=[0.24, 0.69, 0.56, 0.8])

FIGURE 6-13: Dogs as objects of the class Dog.