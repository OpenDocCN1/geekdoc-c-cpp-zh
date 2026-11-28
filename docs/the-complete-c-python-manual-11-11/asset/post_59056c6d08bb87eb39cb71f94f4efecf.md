
## Working with Variables

We've seen some examples of variables in our Python code already but it's always worth going through the way they operate and how Python creates and assigns certain values to a variable.

## VARIOUS VARIABLES

You'll be working with the Python 3 IDLE Shell in this tutorial. If you haven't already, open Python 3 or close down the previous IDLE Shell to clear up any old code.

### STEP 1

In some programming languages you're required to variable make up of a dollar sign to denote a string, which is a variable made up of multiple characters, such as a name of a person. In Python this isn't necessary. For example, in the shell enter: name="David Hayward" (to use your own name, use your name also called David Hayward).

![](img/140ffc487d82ceeb0aea36a604da7885_33_0.png)

### STEP 3

You've seen previously that variables can be concatenated using the plus symbol between the variable names. In our example we can use print (name + " " + title). The middle part between the quotation marks allows us to add a colon and a space, as variables are connected without spaces, so we need to add them manually.

![](img/140ffc487d82ceeb0aea36a604da7885_33_1.png)

### STEP 2

You can check the type of variable in use by the variable inside the brackets. In our example, this would be: type (name). Add a new string variable: title="Descended from Vikings".

![](img/140ffc487d82ceeb0aea36a604da7885_33_2.png)

### STEP 4

You can also combine variables within another variable. For example, to combine both name and title variables into a new character we use: character_name = name + " " + title Then output the content of the new variable as: print (character) Numbers are stored as different variables: age=44 Type (age) Which, as we know, are integers.

![](img/140ffc487d82ceeb0aea36a604da7885_33_3.png)

### STEP 5

However, you can't combine both strings and integer type variables in the same command, as you would a set of similar variables. You need to either turn one into the other or vice versa. When you do try to combine both, you get an error message:

```
print (name + age)
```

![](img/140ffc487d82ceeb0aea36a604da7885_34_0.png)

### STEP 8

This presents a bit of a problem when you want to use, as age + 10 won't work due to being a string variable and an integer. Instead, you need to enter:

```
int(age) + 10
```

This will TypeCast the age string into an integer that can be worked with.

![](img/140ffc487d82ceeb0aea36a604da7885_34_1.png)

### STEP 6

This is a process known as TypeCasting. The Python code is:

```
print (character + " is " + str(age) + " years old.")
```

or you can use:

```
print (character, "is", age, "years old.")
```

Notice again that in the last example, you don't need the spaces between the words in quotes as the commas treat each argument to print separately.

![](img/140ffc487d82ceeb0aea36a604da7885_34_2.png)

### STEP 9

The use of TypeCasting is also important when dealing with floating point arithmetic, remember: numbers that have a decimal point in them. For example, enter:

```
shirt=19.99
```

Now enter `type(shirt)` and you'll see that Python has allocated the number as a 'float', because the value contains a decimal point.

![](img/140ffc487d82ceeb0aea36a604da7885_34_3.png)

### STEP 7

Another example of TypeCasting is when you ask for input from the user, such as a name. For example, enter:

```
age = input ("How old are you? ")
```

All data stored from the Input command is stored as a string variable.

![](img/140ffc487d82ceeb0aea36a604da7885_34_4.png)

### STEP 10

When combining integers and floats, Python usually converts the integer to a float, but it's worth remembering that Python doesn't return the exact value. When converting a float to an integer, Python will always round down to the nearest integer, called truncating; in our case instead of 13.99 it becomes 13.

![](img/140ffc487d82ceeb0aea36a604da7885_34_5.png)

## User Input

We've seen some basic user interaction with the code from a few of the examples earlier, so now would be a good time to focus solely on how you would get information from the user then store and present it.

## USER FRIENDLY

The type of input you want from the user will depend greatly on the type of program you're coding. For example, a game may ask for a character's name, whereas a database can ask for personal details.

### STEP 1

If it's not already open, open the Python 3 IDLE Shell, and start a New File in the Editor. Let's begin with something really simple, enter:

```
print("Hello")
firstname=input("What is your first name? ")
print("Thanks.")
surname=input("And what is your surname? ")
```

![](img/140ffc487d82ceeb0aea36a604da7885_35_0.png)

### STEP 3

Now that we have the user's name stored in a couple of variables we can call them up whenever we want:

```
print("Welcome", firstname, surname, ". I hope you're well today.")
```

![](img/140ffc487d82ceeb0aea36a604da7885_35_1.png)

### STEP 2

Save and execute the code, and as you already no doubt suspected, in the IDLE Shell the program will ask for your first name, storing it as the variable firstname, followed by your surname, also stored in its own variable (surname).

![](img/140ffc487d82ceeb0aea36a604da7885_35_2.png)

### STEP 4

Run the code and you can see a slight issue, the full stop after the surname follows a blank space. To eliminate that we can add a plus sign instead of the comma in the code:

```
print("Welcome", firstname, surname+". I hope you're well today.")
```

![](img/140ffc487d82ceeb0aea36a604da7885_35_3.png)

### STEP 5

You don't always have to include quoted text within the input command. For example, you can ask the user their name, and have the input in the line below:

```python
print("Hello. What's your name?")
name=input()
```

![](img/140ffc487d82ceeb0aea36a604da7885_36_0.png)

### STEP 6

The code from the previous step is often regarded as being a little neater than having a lengthy amount of text in the input command, but it's not a rule that's set in stone, so do as you like in these situations. Expanding on the code, try to:

```python
print("Halt! Who goes there?")
name=input()
```

![](img/140ffc487d82ceeb0aea36a604da7885_36_1.png)

### STEP 7

It's a good start to a text adventure game, perhaps? Now you can expand on it and use the raw input from the user to flesh out the game a little:

```python
if name=="David":
    print("Welcome, good sir. You may pass.")
else:
    print("I know you not. Prepare for battle!")
```

![](img/140ffc487d82ceeb0aea36a604da7885_36_2.png)

### STEP 8

What you've created here is a condition, which we cover soon. In short, we're using the input from the user and measuring it against a condition. So, if the user enters David as their name, the guard will allow them to pass unhindered. Else, if they enter a name other than David, the guard challenges them to a fight.

![](img/140ffc487d82ceeb0aea36a604da7885_36_3.png)

### STEP 9

Just as you learned previously, any input from a user needs to be TypeCast in order to turn it into something else. This creates some interesting additions to the input command. For example:

```python
# Code to calculate rate and distance
print("Input a rate and a distance")
rate = float(input("Rate: "))
```

![](img/140ffc487d82ceeb0aea36a604da7885_36_4.png)

### STEP 10

To finalise the rate and distance code, we can add:

```python
distance = float(input("Distance: "))
print("Time:", (distance / rate))
```

Save and execute the code and enter some numbers. Using the float(input element, we told Python that anything entered is a floating point number rather than a string.

![](img/140ffc487d82ceeb0aea36a604da7885_36_5.png)

## Creating Functions

Now that you've mastered the use of variables and user input, the next step is to tackle functions. You've already used a few functions, such as the print command but Python enables you to define your own functions.

### FUNKY FUNCTIONS

A function is a command that you enter into Python to do something. It's a little piece of self-contained code that takes data, works on it and then returns the result.

### STEP 1

It's not just data that a function works on. They can sort data, change all manner of useful things in Python, such as length or type of items from one format to another and check the length or type of files. Basically, if it's a short word that's followed by brackets. For example, len() or open().

![](img/140ffc487d82ceeb0aea36a604da7885_37_0.png)

### STEP 3

You can pass variables through functions in much the same manner. Let's assume you want the number of letters in a person's surname. You could use the following code (enter text editor for this example):

```
name=input("Enter your surname: ")
count=len(name)
print("Your surname has", count, "letters in it.")
```

Press F5 and save the code to execute it.

![](img/140ffc487d82ceeb0aea36a604da7885_37_1.png)

### STEP 2

A function takes data, usually a variable, works on it and returns the end value. The function is programmed to do and return what the function is programmed on inside the brackets, so if you wanted to know how many letters are in the word antidestablishmentarianism, then you'd enter: len("antidestablishmentarianism") and the number 28 will return.

![](img/140ffc487d82ceeb0aea36a604da7885_37_2.png)

### STEP 4

Python has tens of functions built into it, far too many to get into in the limited space available here. However, to view the list of built-in functions available to Python 3, navigate to www.docs.python.org/3/library/functions.html. These are the predefined functions, but since users have created many more, they're not the only ones available.

![](img/140ffc487d82ceeb0aea36a604da7885_37_3.png)
