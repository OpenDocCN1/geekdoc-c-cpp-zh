Obviously the concept doesn’t apply just to dogs. The world has lots of different cats, too. There’s cute Little Bootsy, with whom you’d be happy to share your bed, and plenty of other felines, such as lions, tigers, and jaguars, with whom you probably wouldn’t.

![](bbox=[0.16, 0.17, 0.22, 0.23])

If you do a web search for living things hierarchy and click Images, you’ll see just how many ways there are to classify all living things, and how inheritance works its way down from the general to the specific living thing.

Even our car analogy can follow along with this. At the top, we have transportation vehicles. Under that, perhaps boats, planes, and automobiles. Under automobiles, we have cars, trucks, vans, and so forth and so on, down to any one specific car. So classes and subclasses are nothing new. What’s new is simply thinking about representing those things as mindless machines that we call computers. So read on to see how you would do that.

From a coding perspective, the easiest way to do inheritance is to create subclasses within a class. The class defines things that apply to all instances of that class. Each subclass defines things that are relevant only to the subclass, without replacing anything that’s coming from the generic parent class.

# Creating the base (main) class

Subclasses inherit all the attributes and methods of some higher-level main class, or parent class, which is usually referred to as the _base class_. This class is just any class, no different from what you’ve seen in this chapter so far. We’ll use a `Member` class again, but we’ll whittle it down to some bare essentials that have nothing to do with subclasses so that you don’t have to dig through irrelevant code. Here is the basic class:

```
# Class is used for all kinds of people.
import datetime as dt

# Base class is used for all kinds of Members.
class Member:
    """ The Member class attributes and methods are for everyone """
    # By default, a new account expires in one year (365 days)
    expiry_days = 365

    # Initialize a member object.
    def __init__(self, first_name, last_name):
        """ Attributes (instance variables) for everybody.
        self.first_name = first_name
        self.last_name = last_name
        # Calculate expiry date from today's date.
        self.expiry_date = dt.date.today() + dt.timedelta(days=self.expiry_days)
```