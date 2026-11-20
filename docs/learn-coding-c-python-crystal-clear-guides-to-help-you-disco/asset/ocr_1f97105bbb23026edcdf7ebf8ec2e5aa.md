# Text Animations

There's a remarkable amount you can do with some simple text and a little Python know-how. Combining what you've already learned, we can create some interesting animation effects from the command line.

# THE FINAL COUNTDOWN

![](bbox=[0.07, 0.315, 0.48, 0.69])

and so on to 10. It'll take some time, but it's worth it in the end. Of course, you can always take a different approach and design the numbers yourself.

The next step of the process is to initialise the code settings and start the countdown:

```
#Initialise settings
start = 10
message = ">>  BLAST OFF!!  <<"
#Start the countdown
for counter in range(start, 0, -1):
    if counter == 10:
        ten()
    elif counter == 9:
        nine()
    elif counter == 8:
        eight()
    elif counter == 7:
        seven()
    elif counter == 6:
        six()
    elif counter == 5:
        five()
    elif counter == 4:
        four()
    elif counter == 3:
        three()
    elif counter == 2:
        two()
    elif counter == 1:
        one()
    time.sleep(1)
os.system('cls' if os.name == 'nt' else 'clear')
```

Let's begin with some example code that will display a large countdown from ten, then clear the screen and display a message. The code itself is quite simple, but lengthy. You will need to start by importing the OS and Time modules, then start creating functions that display the numbers:

```
def one ():
    print("""
    111111
    1.....1
    1.....1
    1.....1
    1.....1
    1.....1
    1.....1
    1.....1
    1.....1
    1.....1
    111.....111
    111.....111
    111.....111
    11111111111
    """)
def two ():
    print("""
    2222222222222
    2.....2.....2.....2
    2.....2.....2.....2
    2.....2.....2.....2
    2.....2.....2.....2
    2.....2.....2.....2
    2222.....222
    22.....2222
    22.....2222
    2.....2.....2
    2.....2.....2
    2.....2.....2
    2222222222222
    """)
def three ():
    print("""
    3333333333333
    3.....3.....3.....3
    3.....3.....3.....3
    3.....3.....3.....3
    3.....3.....3.....3
    3333333.....3.....3
    3.....3.....3.....3
    3.....3.....3.....3
    3.....3.....3.....3
    3333333333333
    """)
```

And finally, we can add a display for the message:

```
#Display the message
print("v^^v^^v^^v^^v^^v^^v^^v^^v^^v^^v^^v")
print("<
    >")
print(message)
print("<
    >")
print("v^^v^^v^^v^^v^^v^^v^^v^^v^^v^^v^^v")
print("\n\n\n")
```

The code in its entirety can be viewed from within our Code Repository: https://bdmpublications.com/ code-portal, where you're free to copy it to your own Python IDLE and use it as you see fit. The end effect is quite good and it'll be worth adding to your own games, or presentations, in Python.

![](bbox=[0.825, 0.8, 0.94, 0.94])