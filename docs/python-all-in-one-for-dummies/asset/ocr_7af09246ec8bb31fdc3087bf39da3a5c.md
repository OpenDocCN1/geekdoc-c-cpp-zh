Replace file with the variable name of the open file. Replace position to indicate where you want to put the pointer. For example, 0 moves the pointer back to the top of the file. The whence is optional; you can use it to indicate where in the file to set the pointer position. Your choices are

+   - 0: Set the position relative to the start of the file.
+   - 1: Set the position relative to the current pointer position.
+   - 2: Set the position relative to the end of the file. Use a negative number for position.

If you omit the whence value, it defaults to 0.

By far the most common use of seek is to just reset the pointer back to the top of the file for another pass through the file. The syntax for this is simply .seek(0).

# Reading and Copying a Binary File

Suppose you have an app that changes a binary file, and you want to always work with a copy of the original file to play it safe. Binary files can be huge, so rather than opening it all at once and risking running out of memory, you can read it in chunks and write it out in chunks. Binary files do not have human-readable content. Nor do they have lines of text. So readline() and readlines() aren't a good choice for looping through binary files, but you can use .read() with a specified size.

Figure 1-7 shows the binarycopy.py file, which makes a copy of any binary file. We take you through that code step-by-step so that you can understand how it works.

The first step is to specify the file you want to copy. We choose happy_pickle.jpg, which, as you can see in the figure, is in the same folder as the binarycopy.py file:

```
# Specify the file to copy.
file_to_copy = 'happy_pickle.jpg'
```