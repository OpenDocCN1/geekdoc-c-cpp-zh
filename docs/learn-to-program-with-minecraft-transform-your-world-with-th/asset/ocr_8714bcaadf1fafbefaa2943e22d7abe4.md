You can put almost any code inside a try-except statement, even other try-except statements. Try it out in the next mission!

# MISSION #15: ONLY NUMBERS ALLOWED

Remember the program you wrote in Mission #14? When you entered an integer value, the program worked exactly as it was supposed to and created a block. But if you entered a string, the program would stop working and show an error, as shown in Figure 4-5.

![](bbox=[0.25, 0.245, 0.905, 0.525])

Figure 4-5: cake is not a number, so the program did not create a block.

This error message makes sense when you’re used to Python. But what if someone who had never used Python before tried to enter a string instead of an integer? They’d get an error message they wouldn’t understand. Your mission is to use error handling to write a message that’s easy to understand.

Open the program blockInput.py that you created in Mission #14. Save the program as blockInputFix.py in the strings folder.

You’ll change the program so it uses a try-except statement when it asks for a block number. Find the last line of code in the program. It should look like this:

```
mc.setBlock(x, y, z, blockType)
```

Add a try statement on the line above this one and add four spaces at the start of the line before the mc.setBlock() function. Next, on the line above setBlock(), add this code to get an input from the user: blockType = int(input("Enter a block type: ")).

Then, on the line just after the setBlock() function, write an except statement. Inside the except statement add a line of code that posts a message to the Minecraft chat to say that the block must be a number: