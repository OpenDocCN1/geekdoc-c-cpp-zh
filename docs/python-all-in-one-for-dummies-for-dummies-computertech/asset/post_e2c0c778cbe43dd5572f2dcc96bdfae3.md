
```python
# Import datetime, give it an alias
import datetime as dt
from dateutil import tz

# UTC time right now
utc_now = dt.datetime.now(tz.tzutc())
print("UTC time right now: {0}".format(
utc_now))

# Convert to NY time
east = utc_now.astimezone(tz.gettz("America/New_York"))
print("Eastern: {0}".format(east))

# Convert to Chicago time
central = utc_now.astimezone(tz.gettz("America/Chicago"))
print("Central: {0}".format(central))

# UTC mountain time
mountain = utc_now.astimezone(tz.gettz("America/Denver"))
print("Mountain: {0}".format(mountain))

# Pacific time
pacific = utc_now.astimezone(tz.gettz("America/Los_Angeles"))
print("Pacific: {0}".format(pacific))
Friday 11/27/20 16:07 PM UTC
Friday 11/27/20 11:07 PM EST
Friday 11/27/20 11:07 PM CST
Friday 11/27/20 11:17 PM MST
Friday 11/27/20 10:07 PM PST
```

FIGURE 1-21: The current date and time for five different time zones.

We didn't say anything about time zone in that date time, so it will automatically be for our time zone. That datetime is stored in a variable named event.

```python
# Import datetime and dateutil tz
import datetime as dt
from dateutil import tz

# July 4 event, 7:00pm time (no specific time zone).
event = dt.datetime(2020, 7, 4, 19, 0, 0)
event = event.replace(tzinfo=tz.tzlocal())
print("Event: {0}".format(event))

event_eastern = event.astimezone(tz.gettz("America/New_York"))
event_central = event.astimezone(tz.gettz("America/Chicago"))
print("Event Central: {0}".format(event_central))

event_mountain = event.astimezone(tz.gettz("America/Denver"))
event_pacific = event.astimezone(tz.gettz("America/Los_Angeles"))
event_utc = event.astimezone(tz.gettz("Etc/UTC"))
Local: 07/04/20 07:00 PM PDT
07/04/20 07:00 PM EDT
07/04/20 05:00 PM MDT
07/04/20 04:00 PM PDT
07/04/20 11:00 PM UTC
```

FIGURE 1-22: Date and time for a scheduled event in multiple time zones.

This line of code shows the date and time, again local, since we didn't say anything about time zone. We added the word "Local." to the start of the text, and put a line break at the end with \n to visually separate it a little from the rest of the output:

```python
# Show local date and time
print("Local: " + f"{event:%XD %I:%M %p} " + "\n")
```

```
Local: 07/04/20 07:00 PM
```

The remaining code calculates the correct datetime for each of five time zones using this code:

```python
name = event.astimezone(gettz("tzname"))
```

The first name is just a variable name we made up, and it could be any valid variable name. In event.astimezone(), the name event refers to the initial event time defined in a previous line. The astimezone() is a built-in datetime function that uses the following syntax:

```python
.astimezone(gettz("tzname"))
```

In each line of code that calculates the date and time for a time zone, we replace tzname with the name of the time zone from the Olson database. As you can see in the output, the datetime of the event for five different time zones is displayed. Note that the USA time zones are daylight savings time (such as EDT). Because we happen to be on the USA east coast, and because the event in question is in July, the correct local time zone is Eastern Daylight Time. When you look at the output of the dates, the first one matches our time zone, as it should, and the times for the remaining dates are adjusted for different time zones.

If you're thinking "Eek, what a complicated mess," you won't get any argument from us. None of this strikes us as intuitive, easy, or in even in the general ballpark of "fun." But if you're in a pinch and really need some time zone information for your data, this shows you how to get it.

![](img/dcee1ad8be3cf272156328b546ca6285_140_0.png)

If you research Python time zones online, you'll probably find that many people recommend using the arrow module rather than the datetime module to make everything easier. We won't get into all of that here, because arrow isn't part of your initial Python installation and this book is hefty enough. (If we tried to cover literally everything, you'd need a wheelbarrow to carry it around.)

## Chapter 2

### Controlling the Action

So far in this book we’ve talked a lot about storing information in computers, mostly in variables that Python and your computer can work with. Having the information there in a form that the computer can work with is certainly critical to getting a computer to do anything. Think of this as the “having” part — having some information with which to work. But now we need to turn our attention to the “doing” part ... actually working with that information to create something useful or entertaining. In this chapter, we cover the most important and the most commonly used operations for making the computer do stuff. We start with something that computers do well, do quickly, and do a lot — make decisions.

### Main Operators for Controlling the Action

You control what your program (and the computer) does by making decisions, which often involves making comparisons. We use operators, such as those in Table 2-1 to make comparisons. These are often referred to as relational operators or comparison operators because by comparing items the computer is determining how two items are related.

### Python Comparison Operators for Decision-Making

| Operator | Meaning |
|---|---|
| == | is equal to |
| != | is not equal to |
| < | is less than |
| > | is greater than |
| <= | is less than or equal to |
| >= | is greater than or equal to |

Python also offers three logical operators, also called Boolean operators that can allow you assess multiple comparisons before making a final decision. Those operators use the English word for, well, basically what they mean, as shown in Table 2-2.

### Python Logical Operators

| Operator | Meaning |
|---|---|
| and | both are true |
| or | one or the other is true |
| not | is not true |

![](img/dcee1ad8be3cf272156328b546ca6285_143_0.png)

In case you’re wondering about that Boolean word, it’s a reference to a guy named George Boole who, in the mid–1800s, helped establish the algebra of logic, which pretty much laid the foundation for today’s computers. Feel free to google his name to learn more if you’re interested.

All these operators are often used in conjunction with if . . . then . . . else type decisions to control exactly what an app or program does. To make such decisions, you use the Python if statements.

### Making Decisions with if

The word if is used a lot in all apps and computer programs to make decisions. The simplest syntax for if is:

```
if condition: do this
do this no matter what
```

So the first do this line is executed only if the condition is true. If the condition is false, that first do this is ignored. Regardless of what the condition turns out to be, the second line is executed next. Notice that neither line is indented. This means a lot in Python, as you'll see shortly. But first, let's do a couple of simple examples with this simple syntax. You can try it for yourself in a Jupyter notebook or .py file if you want to follow along.

Figure 2-1 shows a simple example where the variable named sun receives the string "down." Then an if statement checks to see whether the variable sun contains the word down and, if it does, prints "Good night!" Then it just continues on normally to print I am here. You can see in the output that the result is that both lines are displayed.

![](img/dcee1ad8be3cf272156328b546ca6285_144_0.png)

> Make sure you always use two equal signs with no space between (==) to test equality. It's easy to forget that. If you type it wrong, it won't work as expected.

If you run the same code with some word other than down in the sun variable, then the first print is ignored, but the next line is still executed normally because it's not dependent on the condition being true, as shown in Figure 2-2.

![](img/dcee1ad8be3cf272156328b546ca6285_144_1.png)

In the second example, it's not true that the variable named sun contains True, therefore the rest of that line is ignored and only the next line is executed.

That syntax, where the code to be executed when the condition proves true is on the same line as the if works, but often you want to do more than one thing when the condition proves true. For that, you'll need to indent each line to be executed only if the condition proves true. And code that's not indented below the if is
