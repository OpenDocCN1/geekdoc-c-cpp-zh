arguments and you forget to include even one of them, you will get an error. For example, let's try calling the fancyGreeting() function with no arguments, like this:

```
fancyGreeting()
```

The following error message is displayed:

```
Traceback (most recent call last):
  File "<pyshell#2>", line 1, in <module>
    fancyGreeting()
TypeError: fancyGreeting() takes exactly 1 argument (0 given)
```

This is a useful error message because the last line explains what is wrong with the code. The fancyGreeting() function takes one argument, but because it was given no argument, that caused the error.

You can create a function that takes several arguments. For example, the following program contains a function that says hello to someone, waits a number of seconds, and then says goodbye. The function uses an argument for the person's name and the number of seconds the program will wait:

```
import time

def helloAndGoodbye(personName, secsToWait):
    print("Hello, " + personName)
    time.sleep(secsToWait)
    print("Goodbye, " + personName)

helloAndGoodbye("Mario", 40)
helloAndGoodbye("Steve", 23)
```

Each argument is separated by a comma when the function is defined 1. Then, when the functions are called, the arguments are passed in the same order in which they were defined 2.

**NOTE** You might encounter the terms argument and parameter used almost interchangeably. The parameters of a function define the types of arguments it accepts or requires, and the arguments are the values that you pass to the function when you call it. For simplicity, we'll just use the term argument in this book.

# MISSION #41: BUILD A FOREST

Your mission is to create a forest of trees in Minecraft. Because a forest is just a bunch of trees, we'll create the forest by making a function that builds one tree and then call that function many times to create a forest.