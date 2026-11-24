We also mentioned that you can skip using the prefix if you import items by name. In this case, that means you could call to_date() and mdy() and to_curr() without using the my. prefix. The first line of code would need to be

```
from myfunc import to_date, mdy, to_curr
```

The rest of the code would be the same as in the preceding example, except you can leave off the my. prefixes, as in the following code:

```
# Import all the code from myfunc.py by name.
from myfunc import to_date, mdy, to_curr

# Need dates in this code
from datetime import datetime as dt

# Some simple test data.
string_date = "12/31/2024"
# Convert string date to datetime.date
print(to_date(string_date))

today = dt.today()
# Show today's date in mm/dd/yyyy format.
print(mdy(today))

dollar_amt = 12345.678
# Show this big number in currency format.
print(to_curr(dollar_amt))
```

# Managing Virtual Environments

In the previous chapter, you use pip install to install a couple of Python packages to use for web scraping. Those packages were installed globally, meaning you can now use them in any Python app you create, without having to install them again. That's convenient. However, different apps are likely to use different packages. As you may imagine, things can get very complicated very quickly in a world that contains thousands of apps, each requiring different packages.

Virtual environments provide a way to associate all the packages that your app requires with that app. So if you're working with a team of developers, or sharing your code through GitHub or another service, other developers know exactly which libraries are needed for your code to run. They can also install all the required packages themselves on their own system. Doing so makes their programming