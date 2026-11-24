```
delta_age = (today - birthday)
days_old = delta_age.days
print(days_old, type(days_old))
8261 <class 'int'>
```

To get the number of years, divide the number of days by 365. If you want just the number of years as an integer, use the floor division operator (//) rather than regular division (/). (Floor division removes the decimal portion from the quotient, so you get a whole number.) You can put the result of that calculation in another variable if you like. For example, in the following code, the years_old variable contains a value calculated by dividing days_old by 365:

```
years_old = days_old // 365
print(years_old)
```

If you want the number of months, too, you can ballpark that just by taking the remainder of dividing the days by 365 to get the number of days left. Then floor divide that value by 30 (because on average, each month has about 30 days) to get a good approximation of the number of months. Use % rather than / for division to get just the remainder after the division. Figure 1-18 shows the sequence of events in a Jupyter notebook, with comments to explain what’s going on.

![](bbox=[0.17, 0.48, 0.23, 0.55])

Generative AI can write complicated date/time code for you, too. For example, you can ask Copilot in VS Code, ChatGPT, or other services to write python code to calculate the time between two dates or write python code to display the current date and time in USA format.

FIGURE 1-18: Calculating age in years and months from a Timedelta object.

```
import datetime as dt
# Today's date according to your computer
today = dt.date.today()
# Any birthday expressed as year, month, day
birthday = dt.date(2006, 1, 31)
# Duration between the dates as a timedelta
delta_age = today - birthday
# Duration between dates as a number (of days)
days_old = delta_age.days
# Floor divide days by 365 to get the number of years
years = days_old // 365
# Days left over is remainder of days_old divided by 365.
# Floor divide that remainder by 30 for approximate months.
months = days_old % 365 // 30
# Print in a format for your liking
print(f"You are {years} years and {months} months old.")
You are 18 years and 9 months old.
```