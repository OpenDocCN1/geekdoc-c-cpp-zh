
### STEP 5

You can add a new line to the square code to add some colour:

```
turtle.color("Red")
```

Then you can even change the character to an actual turtle by entering:

```
turtle.shape("turtle")
```

You can also use the command turtle.begin_fill(), and turtle.end_fill() to fill in the square with the chosen colours; red outline, yellow fill in this case.

![](img/e4c13757d4e90165bf028d9da386af01_64_0.png)

### STEP 6

You can see that the Turtle module can draw out some pretty good shapes and become a little more complex as you begin to master the way it works. Enter this example:

```
from turtle import *
color('red', 'yellow')
begin_fill()
while True:
    forward(200)
    left(170)
    if abs(pos()) < 1:
        break
end_fill()
done()
```

It's a different method, but very effective.

![](img/e4c13757d4e90165bf028d9da386af01_64_1.png)

### STEP 7

Another way in which you can display graphics is by using the Pygame module. There are numerous ways in which pygame can help you output graphics to the screen but for now let's look at displaying a predefined image. Start by opening a browser and finding an image, then save it to the folder where you save your Python code.

![](img/e4c13757d4e90165bf028d9da386af01_64_2.png)

### STEP 8

Now let's get the code by importing the Pygame module:

```
import pygame
pygame.init()
img = pygame.image.load("RPi.png")
white = (255, 255, 255)
w = 900
h = 450
screen = pygame.display.set_mode((w, h))
screen.fill((white))
screen.blit(img,(0,0))
pygame.display.flip()
while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
```

### STEP 9

In the previous step you imported pygame, initiated the pygame engine and asked it to import our saved Raspberry Pi logo image, saved as RPi.png. Next you defined the background colour of the window to display the image and the window size as per the actual image dimensions. Finally you have a loop to close the window.

```
w = 900
h = 450
screen = pygame.display.set_mode((w, h))
screen.fill((white))
screen.blit(img,(0,0))
pygame.display.flip()
while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
```

### STEP 10

Press F5 to save and execute the code and your image will be displayed in a new window. Have a play around with the colours, sizes and so on and take time to look up the many functions within the Pygame module too.

![](img/e4c13757d4e90165bf028d9da386af01_64_3.png)

## Using Modules

> Good code is short, simple, and symmetrical; the challenge is figuring out how to get there.
> – Sean Parent (Developer and author)

![](img/e4c13757d4e90165bf028d9da386af01_65_0.png)

A Python module is simply a Python-created source file, which contains the necessary and unique code for custom classes, functions and global variables. You can bind and reference modules to extend functionality, and then create even more spectacular Python programs. Want to see how to better use these modules to add a little something extra to your code? Then read on and learn how they can be used to fashion fantastic code.

- 68 Calendar Module
- 70 Using the Math Module
- 72 OS Module
- 74 Random Module
- 76 Tkinter Module
- 78 Pygame Module
- 82 Basic Animation
- 84 Create Your Own Modules

## Calendar Module

Beyond the Time module, the Calendar module can produce some interesting results when executed within your code. It does far more than simply display the date in the Time module-like format, you can actually call up a wall calendar type display.

### WORKING WITH DATES

The Calendar module is built into Python 3. However, if for some reason it's not installed you can add it using pip install calendar as a Windows administrator, or sudo pip install calendar for Linux and macOS.

### STEP 1

Launch Python 3 and enter: `import calendar` to call up the module and its inherent functions. Once it's loaded into memory, start by entering:

```python
sep=calendar.TextCalendar(calendar.SUNDAY)
sep.prmonth(2019, 9)
```

![](img/e4c13757d4e90165bf028d9da386af01_67_0.png)

### STEP 3

There are numerous functions within the Calendar module that may be of interest to you when forming your own code. For example, you can display the number of leap years between two specific years:

```python
leaps=calendar.leapdays(1900, 2019)
print(leaps)
```

The result is 29, starting from 1904 onward.

![](img/e4c13757d4e90165bf028d9da386af01_67_1.png)

### STEP 2

You can see that the days of September 2019 are displayed in a wall calendar fashion. Naturally you can change the 2019, 9 part of the second line to any year and month you want, a birthday for example (1973, 6). The first line configures TextCalendar to start its week on a Sunday; you can opt for Monday if you prefer.

![](img/e4c13757d4e90165bf028d9da386af01_67_2.png)

### STEP 4

You could even fashion that particular example into a piece of working, user interactive Python code:

```python
import calendar
print(">>>>>>>>Leap Year Calculator<<<<<<<<\n")
y1=int(input("Enter the first year: "))
y2=int(input("Enter the second year: "))
leaps=calendar.leapdays(y1, y2)
print("Number of leap years between", y1, "and", y2, "is:", leaps)
```

![](img/e4c13757d4e90165bf028d9da386af01_67_3.png)

### STEP 5

You can also create a program that will display all the days, weeks and months within a given year:

```
import calendar
year=int(input("Enter the year to display: "))
print(calendar.prcal(year))
```

We're sure you'll agree that's quite a handy bit of code to have to hand.

![](img/e4c13757d4e90165bf028d9da386af01_68_0.png)

### STEP 6

Interestingly we can also list the number of days in a month by using a simple: for loop:

```
import calendar
cal=calendar.TextCalendar(calendar.SUNDAY)
for i in cal.itermonthdays(2019, 6):
    print(i)
```

![](img/e4c13757d4e90165bf028d9da386af01_68_1.png)

### STEP 7

You can see that, at the outset, the code produced some zeros. This is due to the starting day of the week, Sunday in this case, plus overlapping days from the previous month. Meaning the counting of the days will start on Saturday 1st June 2019 and will total 30, as the output correctly displays.

![](img/e4c13757d4e90165bf028d9da386af01_68_2.png)

### STEP 8

You're also able to print the individual months, or days, of the week:

```
import calendar
for name in calendar.month_name:
    print(name)
```

```
import calendar
for name in calendar.day_name:
    print(name)
```

![](img/e4c13757d4e90165bf028d9da386af01_68_3.png)

### STEP 9

The Calendar module also allows us to write the functions in HTML, so that you can display it on a website. Let's start by creating a new file:

```
import calendar
cal=open("/home/pi/Documents/cal.html", "w")
c=calendar.HTMLCalendar(calendar.SUNDAY)
cal.write(c.formatmonth(2019, 1))
cal.close()
```

This code will create an HTML file called cal, open it with a browser and it displays the calendar for January 2019.

![](img/e4c13757d4e90165bf028d9da386af01_68_4.png)

### STEP 10

Of course, you can modify that to display a given year as a web page calendar:

```
import calendar
year=int(input("Enter the year to display as a webpage: "))
cal = open("/home/pi/Documents/cal.html", "w")
cal.write(calendar.HTMLCalendar(calendar.MONDAY).formatyear(year))
cal.close()
```

This code asks the user for a year and then creates the necessary webpage. Remember to change your file destination.

![](img/e4c13757d4e90165bf028d9da386af01_68_5.png)

## Using the Math Module

One of the more used modules you will come across is the Math Module. As we’ve mentioned previously in this book, mathematics is the backbone of programming and there’s an incredible number of uses the Math Module can have in your code.

### E = MC²

The Math Module provides access to a plethora of mathematical functions, from simply displaying the value of Pi, to helping you create complex 3D shapes.

### STEP 1

The Math Module is built-in to Python 3; so there’s no need to PIP install it. As with the other modules present, you can import the module’s function by simply entering `import math` into the Shell, or as part of your code in the Editor.

```python
import math
```

![](img/e4c13757d4e90165bf028d9da386af01_69_0.png)

### STEP 3

As you will no doubt be aware by now, if you know the name of the individual functions within the module you can specifically import them. For instance, the Floor and Ceil functions round down and up a float:

```python
from math import floor, ceil
floor(1.2) # returns 1
ceil(1.2) # returns 2
```

![](img/e4c13757d4e90165bf028d9da386af01_69_1.png)

### STEP 2

Importing the Math Module will give you access to the module’s code. From there, you can call up any of the available functions within Math by using `math`, followed by the name of the function in question. For example, enter:

```python
math.sin(2)
```

This displays the sine of 2.

![](img/e4c13757d4e90165bf028d9da386af01_69_2.png)

### STEP 4

The Math Module can also be renamed as you import it, as with the other modules on offer within Python. This often saves time, but don't forget to make a comment to show someone else looking at your code what you’ve done:

```python
import math as m
m.trunc(123.45) # Truncate removes the fraction
```

![](img/e4c13757d4e90165bf028d9da386af01_69_3.png)
