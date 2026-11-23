# ### PROGRAMMING TIP
Use Both Member and Nonmember Functions

Member functions and friend functions serve a very similar role. In fact, sometimes it is not clear whether you should make a particular function a friend of your class or a member function of the class. In most cases, you can make a function either a member function or a friend and have it perform the same task in the same way. There are, however, places where it is better to use a member function and places where it is better to use a friend function (or even a plain old function that isn't a friend, like the version of equal in Display 11.1). A simple rule to help you decide between member functions and nonmember functions is the following:

+   - Use a member function if the task being performed by the function involves only one object.

+   - Use a nonmember function if the task being performed involves more than one object. For example, the function equal in Display 11.1 (and Display 11.2) involves two objects, so we made a nonmember (friend) function.

Whether you make a nonmember function a friend function or use accessor and mutator functions is a matter of efficiency and personal taste. As long as you have enough accessor and mutator functions, either approach will work.

The choice of whether to use a member or nonmember function is not always as simple as the above two rules. With more experience, you will discover situations in which it pays to violate those rules. A more accurate but harder to understand rule is to use member functions if the task is intimately related to a single object; use a nonmember function when the task involves more than one object and the objects are used symmetrically. However, this more accurate rule is not clear-cut, and the two simple rules given above will serve as a reliable guide until you become more sophisticated in handling objects.

# ### PROGRAMMING EXAMPLE
Money Class (Version 1)

Display 11.3 contains the definition of a class called Money, which represents amounts of U.S. currency. The value is implemented as a single integer value that represents the amount of money as if it were converted to all pennies. For example, $9.95 would be stored as the value 995. Since we use an integer to represent the amount of money, the amount is represented as an exact quantity. We did not use a value of type double because values of type double are stored as approximate values and we want our money amounts to be exact quantities. This integer for the amount of money (expressed as all cents) is stored in a member variable named all_cents. We could use int for the type of the