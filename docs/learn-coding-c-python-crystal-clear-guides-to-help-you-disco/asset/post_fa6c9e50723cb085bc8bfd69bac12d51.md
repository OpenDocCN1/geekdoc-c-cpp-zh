
![](img/e4c13757d4e90165bf028d9da386af01_146_0.png)

## 50 print

BBC BASIC also has some interesting built-in features, such as the value of PI:

```
1 REM Area of a circle
2 CLS
20 Input "Enter the radius: " r
30 let area = PI*r*r
40 print "The area of your circle is: "; area
50 print ""
```

Once downloaded, launch the executable and follow the on-screen instructions to install it. Linux users can find the installation files, as well as full instructions, at: http://beebem-unix.bbcmicro.com/download.html. MacOS users can get everything they need from: http://www.g7jjf.com/.

## BBC BASIC

Once installed and powered up, BeebEm will display the default BBC system start-up, along with a couple of beeps. Those of you old enough to have been in a UK school in the 80s will certainly recall this setup.

![](img/e4c13757d4e90165bf028d9da386af01_146_1.png)

In BASIC, we use line numbers to determine which lines of code run in sequence. For example, to print something to screen we'd enter:

```
10 print "hello"
```

Once you've typed the above in, press Enter and then type:

```
run
```

![](img/e4c13757d4e90165bf028d9da386af01_146_2.png)

We can of course expand the code to include variables, multi-line print statements and so on:

```
1 CLS
10 Input "Hello, what's your name? " n$
20 print
30 print "Hi, " n$ " I hope you're well today."
```

Type RUN to execute the code, you can also type LIST to view the code you've entered.

![](img/e4c13757d4e90165bf028d9da386af01_146_3.png)

As you can see, variables are handled in much the same way as Python, a print statement on its own displays a blank line, and CLS clears the screen – as used in conjunction with the OS module in Python and when running Windows. We're also able to do some maths work, and play around with variables too:

```
1 CLS
10 input "how old are you? " a
20 print
30 if a > 40 print "You're over 40 years old."
40 if a < 40 print "You're under 40 years old."
```

As you'll notice, variables with a dollar ($) represent strings, nothing after the variable, or a hash (#) represent floating point decimals; a whole integer has a % character, and a byte has an ampersand (&). The single quotes after the Print on line 50 indicate a blank line, one for each tick, while REM on line 1 is a comment, and thus ignored by the BASIC compiler.

![](img/e4c13757d4e90165bf028d9da386af01_146_4.png)

Needless to say, there's a lot you can learn, as well as having fun, with BBC BASIC. It's a rainy day project and something that's interesting to show the kids – this is how we rolled back in the 80s, kids!

There are a number of sites you can visit to learn BBC BASIC, such as http://archive.retro-kit.co.uk/bbc.nvg.org/docs.php3.html. See what you can come up with using BBC BASIC, or other BASIC types for different systems, and let us know what you've created.

## OTHER SYSTEMS

Naturally, you don't have to look to the BBC Micro to play around with some retro code. If you grew up with a Commodore 64, then you can always try VICE, the C64 emulator. Likewise, the ZX Spectrum has a slew of great emulators available for every modern system to play around on. In fact, you can probably find an emulator for virtually every 8-bit or 16-bit machine that was produced over the years. Each has their own unique perspective and coding nuances, so find a few and see what you can create.

![](img/e4c13757d4e90165bf028d9da386af01_146_5.png)

## Text Animations

There's a remarkable amount you can do with some simple text and a little Python know-how. Combining what you've already learned, we can create some interesting animation effects from the command line.

### THE FINAL COUNTDOWN

![](img/e4c13757d4e90165bf028d9da386af01_147_0.png)

and so on to 10. It'll take some time, but it's worth it in the end. Of course, you can always take a different approach and design the numbers yourself.

The next step of the process is to initialise the code settings and start the countdown:

```
# Initialise settings
start = 10
message = ">>  BLAST OFF!!  <<"
# Start the countdown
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
# Display the message
print("v^^v^^v^^v^^v^^v^^v^^v^^v^^v^^v^^v")
print("<    >")
print(message)
print("<    >")
print("v^^v^^v^^v^^v^^v^^v^^v^^v^^v^^v^^v")
print("\n\n\n")
```

The code in its entirety can be viewed from within our Code Repository: https://bdmpublications.com/code-portal, where you're free to copy it to your own Python IDLE and use it as you see fit. The end effect is quite good and it'll be worth adding to your own games, or presentations, in Python.

![](img/e4c13757d4e90165bf028d9da386af01_147_1.png)

To extend the code, or make it easier to use, you can always create the number functions in their own Python code, call it Count.py for example, then import Count at the beginning of a new Python file called Countdown.py, along with the OS and Time modules:

```
import os
import time
import count
```

From there, you will need to specify the imported code in the Countdown section:

```
# Start the countdown
for counter in range(start, 0, -1):
    if counter == 10:
        count.ten()
    elif counter == 9:
        count.nine()
    elif counter == 8:
        count.eight()
    elif counter == 7:
        count.seven()
    elif counter == 6:
        count.six()
    elif counter == 5:
        count.five()
    elif counter == 4:
        count.four()
    elif counter == 3:
        count.three()
    elif counter == 2:
        count.two()
    elif counter == 1:
        count.one()
```

This will pull the functions from the imported Count.py and print them to the screen.

### ROCKET LAUNCH

Building on the previous countdown example, we can create an animated rocket that'll launch after the Blast Off!! message has been printed. The code for this would look something like this:

```
def Rocket():
    distanceFromTop = 20
    while True:
        os.system('cls' if os.name == 'nt' else 'clear')
        print("\n" * distanceFromTop)
        print("\n \\\n")
        print("\n ||\n")
        print("\n ||\n")
        print("\n //\\ \n")
        time.sleep(0.2)
        os.system('cls' if os.name == 'nt' else 'clear')
        distanceFromTop -= 1
        if distanceFromTop < 0:
            distanceFromTop = 20
# Launch Rocket
Rocket()
```

Here we've created a new function called Rocket, which produces the effect of an ASCII-like rocket taking off and scrolling upwards; using the distanceFromTop variable.

To use this, add it to the end of the previous countdown code and at the end of the Blast Off!! message, add the following lines:

```
print("\n\n\n\n\n")
input("Press Enter to launch rocket...")
```

This will allow your message to be displayed and then, when the user has hit the Enter button, the rocket will launch.

Again, the code in its entirety can be found in the Code Repository at: https://bdmpublications.com/code-portal.

### ROLLING DIE

Aside from the rocket animation, together with its countdown, another fun bit of text-based animation is that of a rolling dice.

A rolling dice can be a great animation to include in an adventure game, where the player rolls to see what their score is compared to that of an enemy. The highest roller wins the round and the losers' health drops as a result. It's an age-old combat sequence, used mainly in the Dungeon and Dragons board games and Fighting Fantasy novels, but it works well.

The code you'll need to animate a dice roll is:

```
import os
import time
from random import randint
die = [" \n0 \n "] #1
die.append(" 0\n \n0 ") #2
die.append("0 \n0 \n0 ") #3
die.append("0 0\n \n0 0") #4
die.append("0 0\n0 \n0 0") #5
die.append("0 0\n0\n0 0") #6
def dice():
    for roll in range(0,15):
        os.system('cls' if os.name == 'nt' else 'clear')
        print("\n")
        number = randint(0,5)
        print(die[number])
        time.sleep(0.2)
# Main Code Begins
dice()
```

You may need to tweak the 0 entries, to line up the dots on the virtual dice. Once it's done, though, you'll be able to add this function to your adventure game code and call it up whenever your character, or the situation, requires some element of luck, combat or chance roll of the dice.

![](img/e4c13757d4e90165bf028d9da386af01_148_0.png)
