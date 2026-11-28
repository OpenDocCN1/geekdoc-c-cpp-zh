# # Opening Files

In Python you can read text and binary files in your programs. You can also write to file, which is something we will look at next. Reading and writing to files enables you to output and store data from your programs.

# ## OPEN, READ AND WRITE

In Python you create a file object, similar to creating a variable, only pass in the file using the open() function. Files are usually categorised as text or binary.

# ### STEP 1

Start by entering some text into your system's text editor. The text editor is best, not a word processor, as word processors include background formatting and other elements. In our example, we have the poem The Cimmerian, by Robert E Howard. You need to save the file as poem.txt.

![](bbox=[0.065, 0.435, 0.355, 0.635])

# ### STEP 3

If you now enter poem into the Shell, you will get some information regarding the text file you've just asked to be opened. You can now use the poem variable to read the contents of the file:

```
poem.read()
```

Note than a /n entry in the text represents a new line, as you used previously.

![](bbox=[0.505, 0.475, 0.935, 0.635])

# ### STEP 2

You use the open() function to pass the file into a variable as an object. You can name the file object anything you like, but you will need to tell Python the name and location of the text file you're opening:

```
poem=open("/home/pi/Documents/Poem.txt")
```

![](bbox=[0.065, 0.745, 0.485, 0.945])

# ### STEP 4

If you enter poem.read() a second time you will notice that the text has been removed from the file. You will need to enter: poem=open("/home/pi/Documents/Poem.txt") again to recreate the file. This time, however, enter:

```
print(poem.read())
```

This time, the /n entries are removed in favour of new lines and readable text.

![](bbox=[0.505, 0.775, 0.935, 0.945])