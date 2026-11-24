By default, new accounts expire in one year. So this class first sets a class variable name expiry_days to 365 to be used in later code to calculate the expiration date from today's date. As you'll see later, we used a class variable to define expiry_days because we can give it a new value from a subclass.

To keep the code example simple and uncluttered, this version of the Member class accepts only two parameters, first_name and last_name.

Figure 6-15 shows an example of testing the code with a hypothetical member named Joe. Printing Joe's first_name, last_name, and expiry_date shows what you would expect the class to do when passing the first_name Joe and the last_name Anybody. When you run the code, the expiry_date should be one year from the date when you run the code.

```
```python
import datetime as dt

# Base class is used for all kinds of Members.
class Member:
    """ The Member class attributes and methods are for everyone """
    # By default, a new account expires in one year (365 days)
    expiry_days = 365

    def __init__(self, first_name, last_name):
        # Attributes (instance variables) for everybody.
        self.first_name = first_name
        self.last_name = last_name

        # Set expiry_date from today's date.
        self.expiry_date = dt.date.today() + dt.timedelta(days=self.expiry_days)

# Outside the class now.
joe = Member('Joe', 'Anybody')
print(joe.first_name)
print(joe.last_name)
print(joe.expiry_date)

✓ 365
Joe
Anybody
2024-12-19
```
```

# FIGURE 6-15: A simplified Member class.

Now suppose your real intent is to make two different kinds of users, Admins and Users. Both types of users will have the attributes that the Member class offers. So by defining those types of users as subclasses of Member, you automatically give them the same attributes (and methods, if any).