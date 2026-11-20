Let's go back to your golden apple stash. Say you've set myGoldenApples to 2, and you want Python to treat that 2 as a string instead of an integer. Here's how you'd print your message:

```
print("My not-so-secret golden apple stash: " + str(myGoldenApples))
```

This statement outputs the string "My not-so-secret golden apple stash: 2". You can convert floats to strings as well. Say you ate half a golden apple, and now myGoldenApples stores 1.5 apples. str(myGoldenApples) works the same on the 1.5 as it did on the 2. It converts 1.5 to a string so you can include it in your message.

After you've converted numbers to strings, you can concatenate them however you like. Let's have some fun turning numbers into strings and concatenating them!

# CONCATENATING INTEGERS AND FLOATS

If you want to concatenate two pieces of data, they must be strings. But the plus sign is used for both addition and concatenation, so if you're concatenating integers, floats, and other numbers, Python will try to add them instead. You must change number values to strings in order to join them using concatenation.

To join two numbers instead of adding them, just use the str() method:

```
print(str(19) + str(84))
```

Because you told Python to treat the numbers 19 and 84 as strings and concatenate them, this statement outputs 1984 instead of 103, the sum of 19 and 84.

You can use concatenation as many times as you want within a statement. For example:

```
print("The year is " + str(19) + str(84))
```

This line of code outputs The year is 1984.

Now that you have a bit of practice using concatenation, let's put your new skills to the test in the next mission!

# MISSION #13: ADD USERNAMES TO CHAT

When you're playing a game with more than two people, it can be confusing to figure out who is writing a message in Minecraft chat. The obvious solution is to include the user's name at the start of their message. In this mission, you'll modify the program from Mission #12 to include a username for all messages sent to chat.

Open messageInput.py in IDLE and save it as a new file called userChat.py in the same folder. Then add code to take in the user's name as input before taking in their message. The message posted to chat should be in