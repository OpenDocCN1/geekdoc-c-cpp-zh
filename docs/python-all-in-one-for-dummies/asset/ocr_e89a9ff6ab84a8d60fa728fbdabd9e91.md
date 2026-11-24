```
# Initialize a member object.
def __init__(self, first_name, last_name):
    # Attributes (instance variables) for everybody.
    self.first_name = first_name
    self.last_name = last_name

# Method in the base class
def get_status(self):
    return f"{self.first_name} is a Member."

# Subclass for Administrators
class Admin(Member):
    def get_status(self):
        return f"{self.first_name} is an Admin."

# Subclass for regular Users
class User(Member):
    def get_status(self):
        return f"{self.first_name} is a regular User."
```

The Member class, and both the Admin and User classes, have a method named `get_status()`, which shows the member's first name and status. Figure 6-19 shows the result of running that code with an Admin, a User, and a Member who is neither an Admin nor a User. As you can see, the `get_status` called in each case is the `get_status()` associated with the person's subclass (or base class in the case of the person who is a Member but neither an Admin or User).

Python has a built-in `help()` method that you can use with any class to get more information about that class. For example, at the bottom of the code in Figure 6-19, add this line:

```
help(Admin)
```

When you run the code again, you'll see some information about that `Admin` class, as shown in Figure 6-20.

You don't need to worry about all the details in Figure 6-20 right now. The most important section is the one titled `Method resolution order`, which looks like this:

```
Method resolution order:
Admin
Member
builtins.object
```