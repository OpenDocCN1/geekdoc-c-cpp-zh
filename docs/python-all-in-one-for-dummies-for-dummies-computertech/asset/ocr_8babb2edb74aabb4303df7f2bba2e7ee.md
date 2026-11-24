```
else:
    do indented lines here
    ...
do remaining un-indented lines no matter what.
```

Figure 2-6 shows a simple example where we grab the current time from the computer clock using datetime.now(). If the hour of that time is less than 12, then the program shows Good morning! Otherwise, it shows Good afternoon! Regardless of the hour, it prints I hope you are doing well. So if you write such a program and run it in the morning, you get the appropriate greeting followed by I hope you are doing well!, as in Figure 2-6.

```
import datetime as dt
# Get the current date and time
now = dt.datetime.now()
# Make a decision based on hour
if now.hour < 12:
    print("Good morning")
elif now.hour < 18:
    print("Good afternoon")
print("I hope you are doing well")
Good morning
I hope you are doing well!
```

FIGURE 2-6: Print an initial greeting based on time of day.

Now you may look at that and say “Wow, that’s really impressive, Einstein. But what if it’s 11:00 at night? Do you really want to say “Good afternoon”? Yet another question deserving of a resounding Hmm. What we need is an if...else where there are multiple else’s possible. That’s where the elif statement comes into play.

# Handling multiple else’s with elif

When if...else isn’t enough to handle all the possibilities, there’s elif (which, as you may have guessed, is a word made up from else if. An if statement can include any number of elif conditions. You can include or not include a final else statement that executes only if the if and all the previous elifs prove false. In its simplest form, the syntax for an if with elif and else is

```
if condition:
    do these indented lines of code

elif condition:
    do these indented lines of code
    ...

do these un-indented lines of code no matter what.
```