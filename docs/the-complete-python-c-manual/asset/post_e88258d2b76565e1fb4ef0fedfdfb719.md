
## Opening Files

In Python you can read text and binary files in your programs. You can also write to file, which is something we will look at next. Reading and writing to files enables you to output and store data from your programs.

### OPEN, READ AND WRITE

In Python you create a file object, similar to creating a variable, only pass in the file using the open() function. Files are usually categorised as text or binary.

### STEP 1

Start by entering some text into your system's text editor. The text editor is best, not a word processor, as word processors include background formatting and other elements. In our example, we have the poem The Cimmerian, by Robert E Howard. You need to save the file as poem.txt.

![](img/b81521b57a17d06e8550659ac0dc5b51_57_0.png)

### STEP 2

You use the open() function to pass the file into a variable as an object. You can name the file object anything you like, but you will need to tell Python the name and location of the text file you're opening:

```
poem=open("/home/pi/Documents/Poem.txt")
```

![](img/b81521b57a17d06e8550659ac0dc5b51_57_2.png)

### STEP 3

If you now enter poem into the Shell, you will get some information regarding the text file you've just asked to be opened. You can now use the poem variable to read the contents of the file:

```
poem.read()
```

Note that a \n entry in the text represents a new line, as you used previously.

![](img/b81521b57a17d06e8550659ac0dc5b51_57_1.png)

### STEP 4

If you enter poem.read() a second time you will notice that the text has been removed from the file. You will need to enter: poem=open("/home/pi/Documents/Poem.txt") again to recreate the file. This time, however, enter:

```
print(poem.read())
```

This time, the \n entries are removed in favour of new lines and readable text.

![](img/b81521b57a17d06e8550659ac0dc5b51_57_3.png)

### STEP 5

Just as with lists, tuples, dictionaries and so on, you're able to index individual characters of the text. For example:
`poem.read(5)`
Displays the first five characters, whilst again entering:
`poem.read(5)`
Will display the next five. Entering (1) will display one character at a time.

![](img/b81521b57a17d06e8550659ac0dc5b51_58_0.png)

### STEP 6

Similarly, you can display one line of text at a time by using the readline() function. For example:
```python
poem=open("/home/pi/Documents/Poem.txt")
poem.readline()
```
Will display the first line of the text with:
`poem.readline()`
Displaying the next line of text once more.

![](img/b81521b57a17d06e8550659ac0dc5b51_58_2.png)

### STEP 7

You may have guessed that you can pass the readline() function into a variable, thus allowing you to call it again when needed:
```python
poem=open("/home/pi/Documents/Poem.txt")
line=poem.readline()
line
```

![](img/b81521b57a17d06e8550659ac0dc5b51_58_4.png)

### STEP 8

Extending this further, you can use readlines() to grab all the lines of the text and store them as multiple lists. These can then be stored as a variable:
```python
poem=open("/home/pi/Documents/Poem.txt")
lines=poem.readlines()
lines[0]
lines[1]
lines[2]
```

![](img/b81521b57a17d06e8550659ac0dc5b51_58_1.png)

### STEP 9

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

![](img/b81521b57a17d06e8550659ac0dc5b51_58_3.png)

### STEP 10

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

![](img/b81521b57a17d06e8550659ac0dc5b51_58_5.png)

## Writing to Files

The ability to read external files within Python is certainly handy but writing to a file is better still. Using the write() function, you're able to output the results of a program to a file, that you can then read() back into Python.

### WRITE AND CLOSE

The write() function is slightly more complex than read(). Along with the filename you must also include an access mode which determines whether the file in question is in read or write mode.

### STEP 1

Start by opening IDLE and enter the following:

```
t=open("/home/pi/Documents/text.txt","w")
```

Change the destination from /home/pi/Documents to your own system. This code will create a text file called text.txt in write mode using the variable 't'. If there's no file of that name in the location, it will create one. If one already exists, it will overwrite it, so be careful.

![](img/b81521b57a17d06e8550659ac0dc5b51_59_0.png)

### STEP 2

You can now write to the text file using the write() function. This works opposite to read(), writing lines instead of reading them. Try this:

```
t.write("You awake in a small, square room. A single table stands to one side, there is a locked door in front of you.")
```

Note the 109. It's the number of characters you've entered.

![](img/b81521b57a17d06e8550659ac0dc5b51_59_2.png)

### STEP 3

However, the actual text file is still blank (you can check by opening it up). This is because you've written the line of text to the file object but not committed it to the file itself. Part of the write() function is that you need to commit the changes to the file; you can do this by entering:

```
t.close()
```

![](img/b81521b57a17d06e8550659ac0dc5b51_59_1.png)

### STEP 4

If you now open the text file with a text editor, you can see that the line you created has been written to the file. This gives us the foundation for some interesting possibilities: perhaps the creation of your own log file or even the beginning of an adventure game.

![](img/b81521b57a17d06e8550659ac0dc5b51_59_3.png)

### STEP 5

To expand this code, you can reopen the file using ‘a’, for access or append mode. This will add any text at the end of the original line instead of wiping the file and creating a new one. For example:

```
t=open("/home/pi/Documents/text.txt","a")
t.write("\n")
t.write(" You stand and survey your surroundings.\nOn top of the table is some meat, and a cup of\nwater.\n")
```

![](img/b81521b57a17d06e8550659ac0dc5b51_60_0.png)

### STEP 6

You can keep extending the text line by line, ending each with a new line (\n). When you're done, finish the code with t.close() and open the file in a text editor to see the results:

```
t.write("The door is made of solid oak with iron strips. It's bolted from the outside, locking you in. You are a prisoner!\n")
t.close()
```

![](img/b81521b57a17d06e8550659ac0dc5b51_60_2.png)

### STEP 7

There are various types of file access to consider using the open() function. Each depends on how the file is accessed and even the position of the cursor. For example, r+ opens a file in read and write and places the cursor at the start of the file.

![](img/b81521b57a17d06e8550659ac0dc5b51_60_4.png)

### STEP 8

You can pass variables to a file that you've created in Python. Perhaps you want the value of Pi to be written to a file. You can call Pi from the math module, create a new file and pass the output of Pi into the new file:

```
import math
print("Value of Pi is: ",math.pi)
print("\nWriting to a file now...")
```

![](img/b81521b57a17d06e8550659ac0dc5b51_60_1.png)

### STEP 9

Now let's create a variable called pi and assign it the value of Pi:

```
pi=math.pi
```

You also need to create a new file in which to write Pi to:

```
t=open("/home/pi/Documents/pi.txt","w")
```

Remember to change your file location to your own particular system setup.

![](img/b81521b57a17d06e8550659ac0dc5b51_60_3.png)

### STEP 10

To finish, you can use string formatting to call the variable and write it to the file, then commit the changes and close the file:

```
t.write("Value of Pi is: {}".format(pi))
t.close()
```

You can see from the results that you're able to pass any variable to a file.

![](img/b81521b57a17d06e8550659ac0dc5b51_60_5.png)
