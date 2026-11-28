# STEP 5
Just as with lists, tuples, dictionaries and so on, you're able to index individual characters of the text. For example:
`poem.read(5)`
Displays the first five characters, whilst again entering:
`poem.read(5)`
Will display the next five. Entering (1) will display one character at a time.

![](bbox=[0.06, 0.27, 0.49, 0.39])

# STEP 8
Extending this further, you can use readlines() to grab all the lines of the text and store them as multiple lists. These can then be stored as a variable:
```python
poem=open("/home/pi/Documents/Poem.txt")
lines=poem.readlines()
lines[0]
lines[1]
lines[2]
```

![](bbox=[0.5, 0.25, 0.94, 0.39])

# STEP 6
Similarly, you can display one line of text at a time by using the readline() function. For example:
```python
poem=open("/home/pi/Documents/Poem.txt")
poem.readline()
```
Will display the first line of the text with:
`poem.readline()`
Displaying the next line of text once more.

![](bbox=[0.06, 0.54, 0.49, 0.67])

# STEP 9
You can also use the for statement to read the lines of text back to us:
```python
for lines in lines:
    print(lines)
```
Since this is Python, there are other ways to produce the same output:
```python
poem=open("/home/pi/Documents/Poem.txt")
for lines in poem:
    print(lines)
```

![](bbox=[0.5, 0.53, 0.94, 0.67])

# STEP 7
You may have guessed that you can pass the readline() function into a variable, thus allowing you to call it again when needed:
```python
poem=open("/home/pi/Documents/Poem.txt")
line=poem.readline()
line
```

![](bbox=[0.06, 0.79, 0.49, 0.95])

# STEP 10
Let's imagine that you want to print the text one character at a time, like an old dot matrix printer would. You can use the time module mixed with what you've looked at here. Try this:
```python
import time
poem=open("/home/pi/Documents/Poem.txt")
lines=poem.read()
for lines in lines:
    print(lines, end="")
    time.sleep(.15)
```
The output is fun to view, and easily incorporated into your own code.

![](bbox=[0.5, 0.85, 0.94, 0.95])