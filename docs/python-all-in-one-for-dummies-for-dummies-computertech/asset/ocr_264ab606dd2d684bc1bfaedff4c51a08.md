![](bbox=[0.21, 0.05, 0.78, 0.41])

FIGURE 7-6: Code with try, except, handlers, and an else for when there are no exceptions.

# Using try ... except ... else ... finally

If you look at the complete syntax for Python exception handling, you'll see there is one more option at the end, like this:

```
try:
    try to do this
except:
    if x happens, stop here
except Exception as e:
    if something else bad happens, stop here
else:
    if no exceptions, continue on normally here
finally:
    do this code no matter what happened above
```

The finally: block, if included, is the code that runs whether an exception occurs or not. This pattern tends to be used in more complex apps, such as those in which a new chunk of code that's dependent on the availability of some external resource is called after some series of events is carried out. If the resource is available, the code plays out, but if the resource isn't available, some other code executes.