Open the userChat.py file in the strings folder and then save it as chatLoop.py in the whileLoops folder.

To post a new message every time you want to without rerunning the program, add the following to your code:

+   1. Add an infinite while loop to the program.
+   2. Add an if statement to the loop to check whether the user's input is "exit". If the input is "exit", the loop should break.
+   3. Make sure the userName variable is defined before the start of the loop.

When you've added the changes, save your program and run it. A prompt in the Python shell will ask you to type in a username. Do this and press ENTER. The program will then ask you to enter a message. Type a message and then press ENTER. The program will keep asking you to enter a message until you type exit. Figure 7-8 shows my chat program running.

![](bbox=[0.23, 0.36, 0.9, 0.64])

Figure 7-8: I'm chatting with myself.

**BONUS OBJECTIVE: BLOCK CHAT**

Expand the chat feature so users can create blocks. For example, if the user enters "wool", the program creates a wool block. You can do this by adding elif statements to your if statement to check user input.