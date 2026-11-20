This tells Python that you want to display the word String to the user. So to print chocolate to the Python shell, you write:

```
>>> print("chocolate")
```

And that output would be:

```
chocolate
```

You can also use print() to print the values of variables. For example, if you have a variable called name that stores a name as a string, and you want to display it to the screen, you can do this:

```
>>> name = "Steve the Miner"
```

After you store the string "Steve the Miner" in name, you can simply write print(name) to display this output:

```
>>> print(name)
```

```
Steve the Miner
```

Now that you know the basics of strings, complete the mission to say hello to your Minecraft world!

# MISSION #11: HELLO, MINECRAFT WORLD

If you want to chat with other players in Minecraft Pi, the Minecraft Python API lets you send messages to the chat using the postToChat() function. The postToChat() function takes a string as an argument and posts that string to the Minecraft chat window. For example, Listing 4-1 posts "Hello, Minecraft World!" to the chat.

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
mc.postToChat("Hello, Minecraft World!")
```

Listing 4-1: Use Python to send a greeting over Minecraft chat.

Recall that an argument is information that you pass to a function when you call the function. The function needs this information in order to do its job. For example, in the previous chapter, we needed to pass numbers to our functions to define what we wanted them to do. In this case, postToChat() needs a string, such as "Hello, Minecraft World!".

The postToChat() function is similar to the print() function. Both can show strings on the screen, and both can take a variable that stores a string as an argument. The difference is that the print() function outputs strings to the Python shell while postToChat() displays the output in the Minecraft chat.