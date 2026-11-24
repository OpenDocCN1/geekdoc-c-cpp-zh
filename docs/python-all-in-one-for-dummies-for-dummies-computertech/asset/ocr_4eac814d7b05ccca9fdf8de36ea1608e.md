As an alternative, you can give Users a secret code that's just an empty string.
So when you try to print or display it, you get nothing, but you don't get an error
message either. To use this method, just add this to the main Member class:

```
* Default secret code is nothing
self.secret_code = ...
```

So even though you don't do anything with secret_code in the User subclass,
you don't have to worry about throwing an error when you try to access the secret
code for a User. The User will have a secret code, but it will just be an empty
string. Figure 6-18 shows all the code with both subclasses, and also an attempt
to print UII.secret_code, which just displays nothing without throwing an error
message.

```
# import datetime as dt

# Base class to use for all kind of Members.
class Member:
    """Base class member properties and methods for everyone ---
    e by default, a don account expires in one year (365 days).
    expiry_days = 365

    def __init__(self, member_object,
                 first_name, last_name):
        # Properties (instance variables) for everyone.
        self.firstname = first_name
        self.lastname = last_name
        self.start_date = dt.date.fromisoformat(today's date)
        self.expiry_date = dt.date.today() + dt.timedelta(days=self.expiry_days)
        self.secret_code = "" if not is_admin else ""
        self.secret_code = ""

    def method_in_the_base_class:
        def showdata(self):
            print(f"{self.firstname} {self.lastname} expires on {self.expiry_date}")

# Inheritance
class Admin(Member):
    """Admin class doesn't expire for 100 years."""
    expiry_days = 365 * 100  # 100 years

class User(Member):
    """User class parameters go on to Member class.
    # Add any User-specific parameters here.
    # Assign the User constructor to this object.
    self.secret_code = secret_code

# Subclasses for Users
class Admin(User):
    pass

# ---
Admin = Admin("Admin", "Ingot", "EG3510")
print(f"Admin: {Admin.firstname} {Admin.lastname}, {Admin.secret_code}")
print(""" Add a blank line to output.""")
UII = User("UII", "Ingot")
print(UII.firstname, UII.lastname, UII.expiry_date, UII.secret_code)

Annie expires 2128-11-28 PM5510
Oll Gibson 2019-12-06
```

# FIGURE 6-19: The complete Admin and User subclasses.

We left the User subclass with pass as its only statement. In real life, you would
probably come up with more default values or parameters for your other sub-
classes. But the syntax and code is exactly the same as all subclasses, so we won't
dwell on that one. The skills you've learned in this section will work for all your
classes and subclasses.