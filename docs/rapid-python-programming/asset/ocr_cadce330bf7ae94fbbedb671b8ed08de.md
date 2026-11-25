# • Single Quotes

You already wrote your first string print 'I am learning python'. Next, open up the command prompt or terminal and input the following string into the interpreter print 'It's my python'. You should receive an error. It's because of the extra single quote. Now try it with an escape key called the back slash (): print 'It's my python'. If you need a back slash such as in 'the good \ the bad \ the ugly' just add an extra escape key (\).

```
>>> print 'the good \\ the bad \\ the ugly'.
```

the good \ the bad \ the ugly

# • Double Quotes

Your scripts might look a little better if you swap between single and double quotes as needed.

```
>>> print "It's your python"
```

It's your python

# • Triple Quotes ("" or """)

Before we move into triple quotes keep in mind that you can also create a string like 'this'.

```
>>> 'this'
```

'this'

We can create the string but we really don't have to do anything with it. The interpreter will tell you what it is. Next enter the following into the interpreter. (Make sure to enter 3 single quotes before and after). Warning a double quote and single quote together will give a different error.

```
>>> """line 1
... line 2"""
```

'line 1\nline 2'

Notice the (\n) for new line. Try it with print in front of it and it will put the string in two separate lines.

```
>>> print """line 1
... line 2"""
line 1
line 2
```

If you enter "\n" the following string will be displayed on a new line..