for example, "You didn't enter a number! Enter a number next time." Here's what the changed code should look like (notice the four spaces, or indentation, at the start of lines ① and ②):

```
try:
    blockType = int(input("Enter a block type: "))
    mc.setBlock(x, y, z, blockType)
except:
    mc.postToChat("You did not enter a number! Enter a number next time.")
```

The int() function expects to convert the input entered by the user into an integer ①. Because we've added the try-except statement to the program, if the user enters input that contains something that isn't a number (such as letters or symbols), an error will occur. Instead of displaying the normal Python error message, the program will output a string to the chat asking the user to enter only a number ②. You might want to change the chat message so it's a bit more polite!

When you've finished entering a friendlier error message, save the blockInputFix.py file, and run it to admire your handiwork. The result should look something like Figure 4-6.

![](bbox=[0.23, 0.42, 0.9, 0.7])

Figure 4-6: The error message shown in the chat is much easier to understand.

# MISSION #16: SPRINT RECORD

This chapter's final mission combines everything you've learned about variables (Chapter 2) and math operators (Chapter 3) with posting messages to the chat. Your task is to create a record keeper: the program will work out how far the player travels in 10 seconds and display the results in the chat.