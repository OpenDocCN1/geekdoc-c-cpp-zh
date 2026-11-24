```
What on earth the others are here for, I have no idea.\n', 'W. H. Auden\n', 'Ending a sentence with a proposition is something up with I will not put.\n', 'Winston Churchill\n']
```

The square brackets surrounding the output tell you that it’s a list. Each item in the list is surrounded by quotation marks and separated by commas. The \n at the end of each item is the newline character that ends the line in the file.

Unlike readlines() (plural), readline() reads just one line from the file. The line extends from the beginning of the file to just after the first newline character. Executing another readline() reads the next line in the file, and so forth. For example, suppose you run this code:

```
with open('quotes.txt') as f:
    content = f.readline()
    print(content)
```

The output is

```
I've had a perfectly wonderful evening, but this wasn't it.
```

Executing another readline() after this would read the next line. As you may guess, when it comes to readline() and readlines(), you’re likely to want to use some loops to access all the data in a way where you have some more control.

# Looping through a File

You can loop through a file using either readlines() or readline(). The readlines() method always reads in the file as a whole. Which means if the file is very large, you may run out of memory (RAM) before the file has been read in. But if you know the size of the file and it’s relatively small (maybe a few hundred rows of data or less), readlines() is a speedy way to get all the data. Those data will be in a list. So you will then loop through the list rather than a file. You can also loop through binary files, but they don’t have lines of text like text files do. So those you read in “chunks” as you’ll see at the end of this ection.

# Looping with readlines()

When you read a file with readlines(), you read the entire file in one fell swoop as a list. So you don’t really loop through the file one row at a time. Rather, you