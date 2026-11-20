

In this program, the string is hardcoded, meaning it will be the same every time the program runs. But with a single change, you can make it print whatever the user writes! In other words, you can write your own custom messages every time you run the program. You'll create your very own chat program.

To make the program accept input, replace the string “This is the default message.” with the input() function. Give the input() function an argument, such as “Enter your message: ”. Remember to put this string inside the input() function’s parentheses: After you’ve made the changes to the program, run it. You should see a prompt in the Python shell displaying “Enter your message: ”. Enter your message and press ENTER. The message displays in the shell and in the Minecraft chat, as shown in Figure 4-2.

![](img/2b5b059d88b6dd261650731fcdce517a_92_0.png)

Figure 4-2: When I enter a message in the IDLE shell, it’s posted to Minecraft’s chat.

Now your program lets you write a message to display to chat, instead of you having to write the message in your program. See how much easier it is to chat using input?

### BONUS OBJECTIVE: MORE MESSAGES

The program asks for one message, but can you figure out how to make it ask for one message, wait a few seconds (using the sleep() function), and then ask for a second message?

## JOINING STRINGS

Often, you'll need to print a combination of strings. This is called joining, or concatenating, strings, and Python makes it easy.

In Chapter 3 we used the addition operator (+) to add numbers, but you can also use it to concatenate strings. For example:

```python
firstName = "Charles"
lastName = "Christopher"
print(firstName + lastName)
```

The output of print() will be "CharlesChristopher". If you want a space character between the values, you can add a space by using the addition operator like this:

```python
print(firstName + " " + lastName)
```

Python often provides multiple ways to achieve the same result. In this case, you could use a comma to create the space instead:

```python
print(firstName, lastName)
```

Both of these statements will output "Charles Christopher". You can concatenate hardcoded strings with variables that happen to be strings too. Just write the value like you would write any other string:

```python
print("His name is " + firstName + " " + lastName)
```

This will output "His name is Charles Christopher". Putting together blocks of text is useful, but sometimes you'll want to join strings to another data type, like an integer. Python will not let you concatenate a string with an integer; in this case, you need to tell Python to first convert the integer to a string. Let's try it.

## CONVERTING NUMBERS TO STRINGS

Converting one variable type to another is handy. For example, imagine you store the number of golden apples you have, which is an integer, in a variable called myGoldenApples. You want to brag to your friends about how many golden apples you have, because they're rare and you like to brag. You could print a message like "My not-so-secret golden apple stash: " followed by the value stored in myGoldenApples. But before you can include the value of myGoldenApples in the printed message, you have to tell Python to change the integer in myGoldenApples to a string.

The str() function converts non-string data types, like integers and floats, into strings. To convert to a string, put the value you want to convert inside the parentheses of the str() function.

Let's go back to your golden apple stash. Say you've set myGoldenApples to 2, and you want Python to treat that 2 as a string instead of an integer. Here's how you'd print your message:

```python
print("My not-so-secret golden apple stash: " + str(myGoldenApples))
```

This statement outputs the string "My not-so-secret golden apple stash: 2". You can convert floats to strings as well. Say you ate half a golden apple, and now myGoldenApples stores 1.5 apples. str(myGoldenApples) works the same on the 1.5 as it did on the 2. It converts 1.5 to a string so you can include it in your message.

After you've converted numbers to strings, you can concatenate them however you like. Let's have some fun turning numbers into strings and concatenating them!

## CONCATENATING INTEGERS AND FLOATS

If you want to concatenate two pieces of data, they must be strings. But the plus sign is used for both addition and concatenation, so if you're concatenating integers, floats, and other numbers, Python will try to add them instead. You must change number values to strings in order to join them using concatenation.

To join two numbers instead of adding them, just use the str() method:

```python
print(str(19) + str(84))
```

Because you told Python to treat the numbers 19 and 84 as strings and concatenate them, this statement outputs 1984 instead of 103, the sum of 19 and 84.

You can use concatenation as many times as you want within a statement. For example:

```python
print("The year is " + str(19) + str(84))
```

This line of code outputs The year is 1984.

Now that you have a bit of practice using concatenation, let's put your new skills to the test in the next mission!

## MISSION #13: ADD USERNAMES TO CHAT

When you're playing a game with more than two people, it can be confusing to figure out who is writing a message in Minecraft chat. The obvious solution is to include the user's name at the start of their message. In this mission, you'll modify the program from Mission #12 to include a username for all messages sent to chat.

Open messageInput.py in IDLE and save it as a new file called userChat.py in the same folder. Then add code to take in the user's name as input before taking in their message. The message posted to chat should be in the following format: "Anna: I need TNT." You'll need to use concatenation to accomplish this mission.
In the program, find this line of code:

```python
message = input("Enter your message: ")
```

On the line above it, you need to add another variable called username and set its value to input("Please enter a username: "). After you've added the username variable, find this line:

```python
mc.postToChat(message)
```

Using concatenation, join the username and message strings inside the postToChat() function. Add ": " between the two strings so the output has a colon and a space between the username variable and the message variable. Figure 4-3 shows what the output of the finished program should look like.

![](img/2b5b059d88b6dd261650731fcdce517a_95_0.png)

Figure 4-3: Now when I post to chat using my program, it displays my username.

Save your updated program and run it. In the Python shell you will be asked to enter a username. Type your name and press ENTER. Then you'll be prompted to write a message, so do that as well. Your username and message should be displayed in Minecraft chat.

### BONUS OBJECTIVE: A USER WITHOUT A NAME

What happens if you leave the username blank and press ENTER? Why do you think this is?

## CONVERTING STRINGS TO INTEGERS WITH INT()

Like the str() function, which converts non-string data types into strings, the int() function converts non-integer data types into integers.

The int() function is useful when used with the input() function. The input() function returns the user input as a string, but you’ll often want to use this input in math operations. To do that, you’ll first have to convert the input to an integer type using int().

Here’s how it works. Suppose we have already assigned an integer value to a variable called cansOfTunaPerCat, and we want a program that tells us how much tuna gets eaten, depending on the number of cats the user has. Here’s an example of a program we could write

```python
cansOfTunaPerCat = 4
cats = int(input("How many cats do you have? "))
cats = int(cats)
dailyTunaEaten = cats * cansOfTunaPerCat
```

You can do the same thing in a single line by putting one function inside the other:

```python
cats = int(input("How many cats do you have? "))
dailyTunaEaten = cats * cansOfTunaPerCat
```

Now that you know how to convert input into an integer, you can use it to input block types into Minecraft programs.

## MISSION #14: CREATE A BLOCK WITH INPUT

There are tons of block types in Minecraft. Although you can choose lots of blocks in creative mode, many others cannot be used. However, the Python API for Minecraft gives you access to all of the block types and lets you set them using the setBlocks() function.

You’ve used the setBlocks() function before, but you had to hardcode the block type into your program. This means you couldn’t change it while your program was running. Now you can use the input() function. By writing a program that accepts input, every time you run the program you can choose the type of block you want to create. You could create a wool block the first time you run the program, then create iron ore the second time.

In this mission, you’ll write a program that lets your user decide which kind of block they want to set. Copy Listing 4-3 into a new file and save it as blockInput.py in your strings folder.

```python
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
blockType = # Add input() function here
pos = mc.player.getTilePos()
```

