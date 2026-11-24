```
import datetime as dt
# Get the date and time
now = datetime.datetime.now()
# Make a decision based on hour
if now.hour < 12:
    print("Good morning")
else:
    print("Good afternoon")
print("I hope you are doing well!")

Good morning
I hope you are doing well!
```

FIGURE 2-6: Print an initial greeting based on the time of day.

Now you may look at that and say “Wow, that’s impressive. But what if it’s 11:00 at night? Do you really want to say “Good afternoon”? What we need is an ... else for which multiple else statements are possible. That’s where the elif statement, described next, comes into play.

# Handling multiple else statements with elif

When if ... else isn’t enough to handle all the possibilities, there’s elif (which, as you may have guessed, is a word made up from else if). An if statement can include any number of elif conditions. You can include or not include an final else statement that executes only if the if and all the previous elifs prove false.

In its simplest form, the syntax for an if with elif without an else statement is

```
if condition:
    do these indented lines of code
    ...
elif condition:
    do these indented lines of code
    ...
do these un-indented lines of code no matter what
```

Given that structure, it’s possible that none of the indented code will execute. Take a look at this example:

```
light_color = "green"
if light_color == "green":
    print("Go")
elif light_color == "red":
    print("Stop")
print("This code executes no matter what")
```