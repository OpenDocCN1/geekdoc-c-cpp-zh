
### Program Run

```
Enter your exam answers: acddbcbcac
You missed 4 questions: aXdXcXbXcX
Your score is: 64 percent
```

![](img/750b92790cdabe8df976962ba8bc905d_217_0.png)

- 35. How do you find the position of the second uppercase letter in a string?
- 36. How do you print the symbol and position of all punctuation symbols (?!.,;:) contained in a string?
- 37. What changes are needed in the code from Section 4.7.3 if the format of the telephone number requires a space following the right parenthesis?
- 38. Design a loop that examines a string to verify that it contains a sequence of alternating "x" and "o" characters.
- 39. How do you verify that a string contains a valid integer value?

**Practice It** Now you can try these exercises at the end of the chapter: P4.3, P4.10.

## 4.9 Application: Random Numbers and Simulations

> In a simulation, you use the computer to simulate an activity.

A simulation program uses the computer to simulate an activity in the real world (or an imaginary one). Simulations are commonly used for predicting climate change, analyzing traffic, picking stocks, and many other applications in science and business. In many simulations, one or more loops are used to modify the state of a system and observe the changes. You will see examples in the following sections.

### 4.9.1 Generating Random Numbers

Many events in the real world are difficult to predict with absolute precision, yet we can sometimes know the average behavior quite well. For example, a store may know from experience that a customer arrives every five minutes. Of course, that is an average—customers don't arrive in five minute intervals. To accurately model customer traffic, you want to take that random fluctuation into account. Now, how can you run such a simulation in the computer?

> You can introduce randomness by calling the random number generator.

The Python library has a random number generator that produces numbers that appear to be completely random. Calling random() yields a random floating-point number that is ≥ 0 and < 1. Call random() again, and you get a different number. The random function is defined in the random module. The following program calls random() ten times.

```
ch04/randomtest.py
1 ##
2 # This program prints ten random numbers between 0 and 1.
3 #
4 #
from random import random

for i in range(10) :
    value = random()
    print(value)
```

### Program Run

```
0.580742512361
0.907222103296
0.102851584902
0.196652864583
0.957267274444
0.439101769744
0.299604096629
0.679313379668
0.903726139666
0.801120553331
```

Actually, the numbers are not completely random. They are drawn from sequences of numbers that don't repeat for a long time. These sequences are actually computed from fairly simple formulas; they just behave like random numbers (see Exercise P4.26). For that reason, they are often called pseudorandom numbers.

### 4.9.2 Simulating Die Tosses

In actual applications, you need to transform the output from the random number generator into a specific range. For example, to simulate the throw of a die, you need random numbers between 1 and 6.

![](img/750b92790cdabe8df976962ba8bc905d_218_0.png)

Python provides a separate function for generating a random integer within a given range. The function

```
randint(a, b)
```

which is defined in the random module, returns a random integer generator that is between a and b, including the bounds themselves.

Here is a program that simulates the throw of a pair of dice:

```
ch04/dice.py

##
# This program simulates tosses of a pair of dice.
#

from random import randint

for i in range(10) :
    # Generate two random numbers between 1 and 6, inclusive.
    d1 = randint(1, 6)
    d2 = randint(1, 6)

    # Print the two values.
    print(d1, d2)
```

### Program Run

```
1 5
6 4
1 1
4 5
6 4
3 2
4 2
3 5
5 2
4 5
```

### 4.9.3 The Monte Carlo Method

The Monte Carlo method is an ingenious method for finding approximate solutions to problems that cannot be precisely solved. (The method is named after the famous casino in Monte Carlo.) Here is a typical example. It is difficult to compute the number \(\pi\), but you can approximate it quite well with the following simulation.

![](img/750b92790cdabe8df976962ba8bc905d_219_0.png)

Simulate shooting a dart into a square surrounding a circle of radius 1. That is easy: generate random x- and y-coordinates between -1 and 1.

If the generated point lies inside the circle, we count it as a hit. That is the case when \(x^2 + y^2 \le 1\). Because our shots are entirely random, we expect that the ratio of hits / tries is approximately equal to the ratio of the areas of the circle and the square, that is, \(\pi / 4\). Therefore, our estimate for \(\pi\) is \(4 * hits / tries\). This method yields an estimate for \(\pi\) using nothing but simple arithmetic.

![](img/750b92790cdabe8df976962ba8bc905d_219_1.png)

To generate a random floating-point value between -1 and 1, you compute:

```
r = random() # 0 <= r < 1
x = -1 + 2 * r # -1 <= x < 1
```

As r ranges from 0 (inclusive) to 1 (exclusive), x ranges from -1 + 2 x 0 = -1 (inclusive) to -1 + 2 x 1 = 1 (exclusive). In our application, it does not matter that x never reaches 1. The points that fulfill the equation x = 1 lie on a line with area 0.

Here is the program that carries out the simulation:

ch04/montecarlo.py

```
1 ##
2 # This program computes an estimate of pi by simulating dart throws onto a square.
3 #
4
5 from random import random
6
7 TRIES = 10000
8
9 hits = 0
10 for i in range(TRIES) :
11
12 # Generate two random numbers between -1 and 1
13 r = random()
14 x = -1 + 2 * r
15 r = random()
16 y = -1 + 2 * r
17
18 # Check whether the point lies in the unit circle
19 if x * x + y * y < 1 :
20 hits = hits + 1
21
22 # The ratio hits / tries is approximately the same as the ratio
23 # circle area / square area = pi / 4.
24 piEstimate = 4.0 * hits / TRIES
25 print("Estimate for pi:", piEstimate)
```

### Program Run

Estimate for pi: 3.1464

- 40. How do you simulate a coin toss with the random method?
- 41. How do you simulate the picking of a random playing card?
- 42. Why does the loop body in dice.py call randint(1, 6) twice?
- 43. In many games, you throw a pair of dice to get a value between 2 and 12. What is wrong with this simulated throw of a pair of dice?
  sum = randint(2, 12)
- 44. How do you generate a random floating-point number ≥ 0 and < 100?

**Practice It** Now you can try these exercises at the end of the chapter: R4.27, P4.7, P4.25.

## WORKED EXAMPLE 4.2 Bull's Eye

![](img/750b92790cdabe8df976962ba8bc905d_220_0.png)

Problem Statement Develop a graphics program that draws a target with alternating black and white rings on a light gray background and a red bull's eye in the center. The number of rings in the target should be obtained from the user but it must be between 2 and 10. Each ring should be 25 pixels wide and the bull's eye should have a diameter that is twice the width of the rings. The outermost ring must be colored black with each subsequent ring alternating between white and black. Finally, the size of the graphics window should be based on the size of the target with the outer ring offset 10 pixels from all four sides of the window.

![](img/750b92790cdabe8df976962ba8bc905d_220_1.png)

### Step 1 Define constant variables.

You should define constant variables for the constraints and sizes specified in the problem statement. This also makes it easy to change these constraints, if necessary.

The problem description specifies several magic numbers:

```
MIN_NUM_RINGS = 2
MAX_NUM_RINGS = 10
RING_WIDTH = 25
TARGET_OFFSET = 10
```

### Step 2 Obtain the number of rings from the user.

Because there is a limitation on the number of rings contained in the target, we need to validate the user input.

```
numRings = int(input("Enter # of rings in the target: "))
While number of rings is outside the valid range
Print an error message.
numRings = int(input("Re-enter # of rings in the target: "))
```

### Step 3 Determine how the rings will be drawn.

Each ring can be drawn as a filled circle, with the individual circles drawn on top of each other. The inner circles will fill the center part of the larger circles, thus creating the ring effect.

### Step 4 Determine the size of the graphics window.

The size of the window is based on the size of the target, which is the size of the outer ring. To determine the radius of the outer ring we can sum the widths of all the rings and the radius of the bull's eye (which is equal to the width of a ring). We know the number of rings and the width of each ring, so the computation is

```
outer ring radius = (number of rings + 1) x ring width
```

The size of the target is simply the diameter of the outer ring, or 2 times its radius:

```
target size = 2 x outer ring radius
```

Finally, the target is offset from the window border by TARGET_OFFSET pixels. Accounting for the offset and the size of the target, we can compute the size of the window as

```
window size = target size + 2 x TARGET_OFFSET
```

### Step 5 Draw the rings of the target.

To draw the rings of the target, we start with the outermost circle and work our way inward. We can use a basic for loop that iterates once for each ring and includes several steps:

- Initialize circle parameters.
- for i in range(numRings) :
- Select circle color.
- Draw the circle.
- Adjust circle parameters.

To select the color used to draw the circle, we can base our decision on the value of the loop variable i. Because the loop variable starts at 0, a black circle will be drawn each time the loop variable is even and a white circle will be drawn each time it's odd.

```
If i is even
canvas.setColor("black")
Else
canvas.setColor("white")
```

To draw the circle, use the drawOval canvas method with both the width and height of the bounding box set to the diameter of the circle. The drawOval method also requires the position of the upper-left corner of the bounding box:

```
canvas.drawOval(x, y, diameter, diameter)
```

The diameter of each inner circle will decrease by 2 times the ring width and the position of the bounding box will move inward by a ring width in both directions.
