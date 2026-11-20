
## STEP 4

If the Pygame window still won't close don't worry, it's just a discrepancy between the IDLE (which is written with Tkinter) and the Pygame module. If you run your code via the command line, it closes perfectly well.

![](img/e4c13757d4e90165bf028d9da386af01_78_0.png)

## STEP 5

You're going to shift the code around a bit now, running the main Pygame code within a while loop; it makes it neater and easier to follow. We've downloaded a graphic to use and we need to set some parameters for pygame:

```
import pygame
pygame.init()
running=True
while running:
    gamewindow=pygame.display.set_mode((800,600))
    pygame.display.set_caption("Adventure Game")
    black=(0,0,0)
    white=(255,255,255)
    img=pygame.image.load("/home/pi/Downloads/sprite1.png")
    def sprite(x,y):
        gamewindow.blit(img, (x,y))
    x=(800*0.45)
    y=(600*0.8)
    gamewindow.fill(white)
    sprite(x,y)
    pygame.display.update()
    for event in pygame.event.get():
        if event.type==pygame.QUIT:
            running=False
```

![](img/e4c13757d4e90165bf028d9da386af01_78_1.png)

## STEP 6

Let's quickly go through the code changes. We've defined two colours, black and white together with their respective RGB colour values. Next we've loaded the downloaded image called sprite1.png and allocated it to the variable img; and also defined a sprite function and the Blit function will allow us to eventually move the image.

```
import pygame
from pygame.locals import *
pygame.init()
running=True
while running:
    gamewindow=pygame.display.set_mode((800,600))
    pygame.display.set_caption("Adventure Game")
    black=(0,0,0)
    white=(255,255,255)
    img=pygame.image.load("/home/pi/Downloads/sprite1.png")
    def sprite(x,y):
        gamewindow.blit(img, (x,y))
    x=(800*0.45)
    y=(600*0.8)
    gamewindow.fill(white)
    sprite(x,y)
    pygame.display.update()
    for event in pygame.event.get():
        if event.type==QUIT:
            running=False
pygame.quit()
```

## STEP 7

Now we can change the code around again, this time containing a movement option within the while loop, and adding the variables needed to move the sprite around the screen:

```
import pygame
from pygame.locals import *
pygame.init()

running=True

gamewindow=pygame.display.set_mode((800,600))
pygame.display.set_caption("Adventure Game")
black=(0,0,0)
white=(255,255,255)
img=pygame.image.load("/home/pi/Downloads/sprite1.png")

def sprite(x,y):
    gamewindow.blit(img, (x,y))

x=(800*0.45)
y=(600*0.8)
xchange=0
imgspeed=0
while running:
    for event in pygame.event.get():
        if event.type==QUIT:
            running=False

        if event.type == pygame.KEYDOWN:
            if event.key==pygame.K_LEFT:
                xchange=-5
            elif event.key==pygame.K_RIGHT:
                xchange=5
        if event.type==pygame.KEYUP:
            if event.key==pygame.K_LEFT or event.key==pygame.K_RIGHT:
                xchange=0

    x += xchange

    gamewindow.fill(white)
    sprite(x,y)
    pygame.display.update()

pygame.quit()
```

![](img/e4c13757d4e90165bf028d9da386af01_79_0.png)

## STEP 8

Copy the code down and using the left and right arrow keys on the keyboard you can move your sprite across the bottom of the screen. Now, it looks like you have the makings of a classic arcade 2D scroller in the works.

```
import pygame
from pygame.locals import *
pygame.init()

running=True

gamewindow=pygame.display.set_mode((800,600))
pygame.display.set_caption("Adventure Game")
black=(0,0,0)
white=(255,255,255)
img=pygame.image.load("/home/pi/Downloads/sprite1.png")

def sprite(x,y):
    gamewindow.blit(img, (x,y))

x=(800*0.45)
y=(600*0.8)
xchange=0
imgspeed=0
while running:
    for event in pygame.event.get():
        if event.type==QUIT:
            running=False

        if event.type == pygame.KEYDOWN:
            if event.key==pygame.K_LEFT:
                xchange=-5
            elif event.key==pygame.K_RIGHT:
                xchange=5
        if event.type==pygame.KEYUP:
            if event.key==pygame.K_LEFT or event.key==pygame.K_RIGHT:
                xchange=0

    x += xchange

    gamewindow.fill(white)
    sprite(x,y)
    pygame.display.update()

pygame.quit()
```

## STEP 9

You can now implement a few additions and utilise some previous tutorial code. The new elements are the Subprocess module, of which one function allows us to launch a second Python script from within another; and we're going to create a New File called pygamext.py:

- pygame.display.flip()
- clock.tick(60)
- continue
- break
- pygame.quit()

```
import pygame
import time
import subprocess
pygame.init()
screen = pygame.display.set_mode((800, 250))
clock = pygame.time.Clock()
font = pygame.font.Font(None, 25)
pygame.time.set_timer(pygame.USEREVENT, 200)
def text_generator(text):
    tmp = ''
    for letter in text:
        tmp += letter
        if letter != ' ':
            yield tmp
class DynamicText(object):
    def __init__(self, font, text, pos, autoreset=False):
        self.done = False
        self.font = font
        self.text = text
        self.gen = text_generator(self.text)
        self.pos = pos
        self.autoreset = autoreset
        self.update()
    def reset(self):
        self._gen = text_generator(self.text)
        self.done = False
        self.update()
    def update(self):
        if not self.done:
            try: self.rendered = self.font.render(next(self._gen), True, (0, 128, 0))
            except StopIteration:
                self.done = True
                time.sleep(10)
                subprocess.Popen("python3 /home/pi/Documents/Python\\ Code/pygame1.py 1", shell=True)
    def draw(self, screen):
        screen.blit(self.rendered, self.pos)
text=("A long time ago, a barbarian strode from the frozen north. Sword in hand...")
message = DynamicText(font, text, (65, 120), autoreset=True)
while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT: break
        if event.type == pygame.USEREVENT: message.update()
    else:
        screen.fill(pygame.color.Color('black'))
        message.draw(screen)
```

![](img/e4c13757d4e90165bf028d9da386af01_80_0.png)

## STEP 10

When you run this code it will display a long, narrow Pygame window with the intro text scrolling to the right. After a pause of ten seconds, it then launches the main game Python script where you can move the warrior sprite around. Overall the effect is quite good but there's always room for improvement.

![](img/e4c13757d4e90165bf028d9da386af01_80_1.png)

## Basic Animation

Python’s modules make it relatively easy to create shapes, or display graphics and animate them accordingly. Animation though, can be a tricky element to get right in code. There are many different ways of achieving the same end result and we’ll show you one such example here.

## LIGHTS, CAMERA, ACTION

The Tkinter module is an ideal starting point for learning animation within Python. Naturally, there are better custom modules out there, but Tkinter does the job well enough to get a grasp on what’s needed.

## STEP 1

Let’s make a bouncing ball animation. First, we will need to create a canvas (window) and the ball to animate:

```
from tkinter import *
import time

gui = Tk()
gui.geometry("800x600")
gui.title("Pi Animation")
canvas = Canvas(gui,
width=800,height=600,bg='white')
canvas.pack()

ball1 = canvas.create_oval(5,5,60,60, fill='red')
gui.mainloop()
```

## STEP 2

Save and Run the code. You will see a blank window appear, with a red ball sitting in the upper left corner of the window. While this is great, it’s not very animated.

Let’s add the following code:

```
a = 5
b = 5

for x in range(0,100):
    canvas.move(ball1,a,b)
    gui.update()
    time.sleep(.01)
```

![](img/e4c13757d4e90165bf028d9da386af01_81_0.png)

## STEP 3

Insert the new code between the ball1 = canvas.create_oval(5,5,60,60, fill='red') line and the gui.mainloop() line. Save it and Run. You will now see the ball move from the top left corner of the animation window, down to the bottom right corner. You can alter the speed in which the ball traverses the window by altering the time.sleep(.01) line. Try (.05).

![](img/e4c13757d4e90165bf028d9da386af01_81_1.png)

## STEP 4

The canvas.move(ball1,a,b) line is the part that moves the ball from one corner to the other; obviously with both a and b equalling 5. We can change things around a bit already, such as the size and colour of the ball, with the line: ball1 = canvas.create_oval(5,5,60,60, fill='red') and we can change the values of a and b to something else.

```
ball1 = canvas.create_oval(7,7,60,60, fill='red')
a = 8
b = 3

for x in range(0,100):
    canvas.move(ball1,a,b)
    gui.update()
    time.sleep(.05)
```
