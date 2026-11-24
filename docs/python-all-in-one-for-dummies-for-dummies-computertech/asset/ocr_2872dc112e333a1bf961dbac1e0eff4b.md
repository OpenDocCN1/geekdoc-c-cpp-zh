# Passing multiple values to a function

So far in all our examples we've passed just one value to the function. But you can pass as many...

u want to pass the user's first name, last name, and tion. You could define those three parameters like this:

```
defstring: * Practice function
bring the function ***
+ * + iname)
datestring)
```

ameters is optional. So when calling the function, you , like this:

```
2/31/2019')
```

nd the output from passing in three values.

```
ing: # Practice function
the function
* datestring
2019')
12/31/2019
```

ot all) optional parameters with multiple parame- es are the last ones entered. For example, consider work right:

```
, datestring):
```

that arrangement, you get an error that reads default argument. This is trying to tell you that if you want to list both required parameters and optional parameters in a function, you have to put in all the required ones first (in any order). Then the optional parameters can be listed after that with their = signs (in any order). So this would work fine:

```
def hello(fname, lname, datestring=''):
msg = 'Hello ' + fname + ' ' + lname
```