
## STEP 5

This naturally means you can incorporate various functions into your own code, such as:

```python
time.strftime("%a")
time.strftime("%b")
time.strftime("%b")
time.strftime("%H")
time.strftime("%H%M")
```

![](img/e4c13757d4e90165bf028d9da386af01_56_0.png)

## STEP 8

You saw at the end of the previous section, in the code to calculate Pi to however many decimal places the users wanted, you can time a particular event in Python. Take the code from above and alter it slightly by including:

```python
start_time=time.time()
```

Then there's:

```python
endtime=time.time()-start_time
```

![](img/e4c13757d4e90165bf028d9da386af01_56_1.png)

## STEP 6

Note the last two entries, with %H and %H%M, as you can see these are the hours and minutes and as the last entry indicates, entering them as %H%M doesn't display the time correctly in the Shell. You can easily rectify this with:

```python
time.strftime("%H:%M")
```

![](img/e4c13757d4e90165bf028d9da386af01_56_2.png)

## STEP 9

The output will look similar to the screenshot below. The timer function needs to be either side of the input statement, as that's when the variable name is being created, depending on how long the user took to log in. The length of time is then displayed on the last line of the code as the endtime variable.

![](img/e4c13757d4e90165bf028d9da386af01_56_3.png)

## STEP 7

This means you're going to be able to display something either the current time or the time when something occurred, such as a user entering their name. Try this code in the Editor:

```python
import time
name=input("Enter login name: ")
print("Welcome", name, "\\d")
print("User:", name, "logged in at", time.strftime("%H:%M"))
```

Try to extend it further to include day, month, year and so on.

![](img/e4c13757d4e90165bf028d9da386af01_56_4.png)

## STEP 10

There's a lot that can be done with the Time module; some of it is quite complex too, such as displaying the number of seconds since January 1st 1970. If you want to drill down further into the Time module, then in the Shell enter: help(time) to display the current Python version help file for the Time module.

![](img/e4c13757d4e90165bf028d9da386af01_56_5.png)

## Opening Files

In Python you can read text and binary files in your programs. You can also write to file, which is something we will look at next. Reading and writing to files enables you to output and store data from your programs.

### OPEN, READ AND WRITE

In Python you create a file object, similar to creating a variable, only pass in the file using the open() function. Files are usually categorised as text or binary.

### STEP 1

Start by entering some text into your system's text editor. The text editor is best, not a word processor, as word processors include background formatting and other elements. In our example, we have the poem The Cimmerian, by Robert E Howard. You need to save the file as poem.txt.

![](img/e4c13757d4e90165bf028d9da386af01_57_0.png)

### STEP 3

If you now enter poem into the Shell, you will get some information regarding the text file you've just asked to be opened. You can now use the poem variable to read the contents of the file:

```python
poem.read()
```

Note that a \n entry in the text represents a new line, as you used previously.

![](img/e4c13757d4e90165bf028d9da386af01_57_1.png)

### STEP 2

You use the open() function to pass the file into a variable as an object. You can name the file object anything you like, but you will need to tell Python the name and location of the text file you're opening:

```python
poem=open("/home/pi/Documents/Poem.txt")
```

![](img/e4c13757d4e90165bf028d9da386af01_57_2.png)

### STEP 4

If you enter poem.read() a second time you will notice that the text has been removed from the file. You will need to enter: poem=open("/home/pi/Documents/Poem.txt") again to recreate the file. This time, however, enter:

```python
print(poem.read())
```

This time, the \n entries are removed in favour of new lines and readable text.

![](img/e4c13757d4e90165bf028d9da386af01_57_3.png)

### STEP 5

Just as with lists, tuples, dictionaries and so on, you're able to index individual characters of the text. For example:

```python
poem.read(5)
```

Displays the first five characters, whilst again entering:

```python
poem.read(5)
```

Will display the next five. Entering (1) will display one character at a time.

![](img/e4c13757d4e90165bf028d9da386af01_58_0.png)

### STEP 8

Extending this further, you can use readlines() to grab all the lines of the text and store them as multiple lists. These can then be stored as a variable:

```python
poem=open("/home/pi/Documents/Poem.txt")
lines=poem.readlines()
lines[0]
lines[1]
lines[2]
```

![](img/e4c13757d4e90165bf028d9da386af01_58_1.png)

### STEP 6

Similarly, you can display one line of text at a time by using the readline() function. For example:

```python
poem=open("/home/pi/Documents/Poem.txt")
poem.readline()
```

Will display the first line of the text with:

```python
poem.readline()
```

Displaying the next line of text once more.

![](img/e4c13757d4e90165bf028d9da386af01_58_2.png)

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

![](img/e4c13757d4e90165bf028d9da386af01_58_3.png)

### STEP 7

You may have guessed that you can pass the readline() function into a variable, thus allowing you to call it again when needed:

```python
poem=open("/home/pi/Documents/Poem.txt")
line=poem.readline()
line
```

![](img/e4c13757d4e90165bf028d9da386af01_58_4.png)

### STEP 10

Let's imagine that you want to print the text one character at a time, like an old dot matrix printer would. You can use the Time module mixed with what you've looked at here. Try this:

```python
import time
poem=open("/home/pi/Documents/Poem.txt")
lines=poem.read()
for lines in lines:
    print(lines, end="")
    time.sleep(.15)
```

The output is fun to view, and easily incorporated into your own code.

![](img/e4c13757d4e90165bf028d9da386af01_58_5.png)

## Writing to Files

The ability to read external files within Python is certainly handy but writing to a file is better still. Using the write() function, you’re able to output the results of a program to a file, that you can then read() back into Python.

### WRITE AND CLOSE

The write() function is slightly more complex than read(). Along with the filename you must also include an access mode which determines whether the file in question is in read or write mode.

### STEP 1

Start by opening IDLE and enter the following:

```python
t=open("/home/pi/Documents/text.txt","w")
```

Change the destination from /home/pi/Documents to your own system. This code will create a text file called text.txt in write mode using the variable ‘t’. If there’s no file of that name in the location, it will create one. If one already exists, it will overwrite it, so be careful.

![](img/e4c13757d4e90165bf028d9da386af01_59_0.png)

### STEP 2

You can now write to the text file using the write() function. This works opposite to read(), writing lines instead of reading them. Try this:

```python
t.write("You awake in a small, square room. A single table stands to one side, there is a locked door in front of you.")
```

Note the 109. It’s the number of characters you’ve entered.

![](img/e4c13757d4e90165bf028d9da386af01_59_1.png)

### STEP 3

However, the actual text file is still blank (you can check by opening it up). This is because you’ve written the line of text to the file object but not committed it to the file itself. Part of the write() function is that you need to commit the changes to the file; you can do this by entering:

```python
t.close()
```

![](img/e4c13757d4e90165bf028d9da386af01_59_2.png)

### STEP 4

If you now open the text file with a text editor, you can see that the line you created has been written to the file. This gives us the foundation for some interesting possibilities: perhaps the creation of your own log file or even the beginning of an adventure game.

![](img/e4c13757d4e90165bf028d9da386af01_59_3.png)
