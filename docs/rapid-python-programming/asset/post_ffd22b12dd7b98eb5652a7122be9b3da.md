
```python
while 1:
    for event in pygame.event.get(): # event handling
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_LEFT:
                xChange = -10
                yChange = 0
            elif event.key == pygame.K_RIGHT:
                xChange = 10
                yChange = 0
            elif event.key == pygame.K_UP:
                yChange = -10
                xChange = 0
            elif event.key == pygame.K_DOWN:
                yChange = 10
                xChange = 0
            # if x > 800 or x <= 0 or y >= 600 or y < 0: # border
            # break
            if x == 700:
                xChange = -10
                yChange = 0
            elif x == -10:
                xChange = 0
                yChange = 0
            x += xChange
            y += yChange
            display.fill(white) # not rendered without update
            pygame.draw.rect(display, black, [x, y, 10, 10]) # coords, w,h
            pygame.display.update()
            clock.tick(10)
pygame.quit()
quit()
```

Results: When the rectangle scrolls to the right and reaches position '700', it will bounce in the opposite direction. However, when the rectangle reaches position '10', it stops everything. This is a great example of a logic problem. Adjust the value of 'xChange=0' to '10' in the 'elif' statement and now the rectangle bounces back and forth across the screen as continues moving while the keys are pressed.

```python
while 1:
    k = pygame.key.get_pressed()
    if k[pygame.K_UP]:
        y -= 10
    if k[pygame.K_DOWN]:
        y += 10
```

## 16.2.4 Game loops and text

This next script will cover various loops that most pygame tutorials pass up. Nested loops can be quite powerful when utilized correctly. A splash screen is nice to have and the same code could be considered a transition point to another level or scene.

```python
#gameloop1.py
import pygame
white = (255, 255, 255) # RGB values
black = (0, 0, 0)
green = (0, 255, 0)
red = (255, 0, 0)
yellow = (255, 255, 0)
blue = (0, 0, 255)
pygame.init()
display = pygame.display.set_mode((800, 600))
clock = pygame.time.Clock()
font = pygame.font.SysFont(None, 25)
def splash():
    intro = True
    while intro:
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                quit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_c:
                    intro = False
                if event.key == pygame.K_q:
                    pygame.quit()
                    quit()
        display.fill(white)
        message("Welcome!!!", black, 300, 300)
        message("Press 'c' to continue or 'q' to Quit", black, 300, 400)
        pygame.display.update()
        clock.tick(15)
def message(msg, color, posx, posy):
    mytext = font.render(msg, True, color)
    display.blit(mytext, [posx, posy])
def game():
    exit = False
    over = False
    x = 300; y = 300
    xChange = 0; yChange = 0
    while not exit: # exit loop
        while over == True: # over loop
            display.fill(blue)
            message("Game over 'c' to continue 'q' to quit", yellow, 300, 300)
            pygame.display.update()
            for event in pygame.event.get():
                if event.type == pygame.QUIT:
                    over = False
                    exit = True
                if event.type == pygame.KEYDOWN:
                    if event.key == pygame.K_q:
                        exit = True
                        over = False
                    if event.key == pygame.K_c:
                        game()
        for event in pygame.event.get(): # event handling
            if event.type == pygame.QUIT:
                exit = True
            k = pygame.key.get_pressed()
            if k[pygame.K_LEFT]:
                xChange = -10
            elif k[pygame.K_RIGHT]:
                xChange += 10
            elif k[pygame.K_UP]:
                yChange -= 10
            elif k[pygame.K_DOWN]:
                yChange += 10
            else:
                xChange = 0
                yChange = 0
        if x == 700: # borders
            xChange = -10
            yChange = 0
        if x == 10:
            xChange = 10
            yChange = 0
        if y == 500:
            yChange = -10
            xChange = 0
        if y == 10:
            over = True
        x += xChange # continue from previous location
        y += yChange
        display.fill(black) # not rendered without update
        message("Move square in any direction...", yellow, 300, 50)
        message("Too far up exits loop...", yellow, 300, 70)
        pygame.draw.rect(display, white, [x, y, 20, 20]) # coords, w,h
        pygame.display.update()
        clock.tick(10)
    pygame.quit()
    quit()
splash()
game()
```

## Figure 0.3: Pygame Transition Screens

Welcome!!!

Press 'c' to continue or 'q' to Quit

Move square in any direction...
Too far up exits loop...

![](img/500fa2fbde6ba78103d41f877ba6eb8c_215_0.png)

![](img/500fa2fbde6ba78103d41f877ba6eb8c_216_0.png)

A couple of new things have been introduced such as font(), message(), and blit(). Also note that 'x' and 'y' needed to be moved into the main loop for the game.

## 16.2.5 Images

In this section, we introduce image.load(), and random(). Don't forget the display.update().

```python
#image1.py
import pygame
import random
white = (255, 255, 255) # RGB values
black = (0, 0, 0)
green = (0, 255, 0)
red = (255, 0, 0)
yellow = (255, 255, 0)
blue = (0, 0, 255)
pygame.init()
display = pygame.display.set_mode((800, 600))
clock = pygame.time.Clock()
font = pygame.font.SysFont(None, 25)
bg = pygame.image.load("gimpbackground.png")
star = pygame.image.load("astor1.png")
def message(msg, color, posx, posy):
    mytext = font.render(msg, True, color)
    display.blit(mytext, [posx, posy])
def game():
    exit = False
    x = 300; y = 300
    xChange = 0; yChange = 0
    boxX = round(random.randrange(0, 800 - 10) / 10.0) * 10.0
    boxY = round(random.randrange(0, 600 - 10) / 10.0) * 10.0
    while not exit: # exit loop
        for event in pygame.event.get(): # event handling
            if event.type == pygame.QUIT:
                exit = True
        k = pygame.key.get_pressed()
        if k[pygame.K_LEFT]:
            xChange -= 10
        elif k[pygame.K_RIGHT]:
            xChange += 10
        elif k[pygame.K_UP]:
            yChange -= 10
        elif k[pygame.K_DOWN]:
            yChange += 10
        else:
            xChange = 0
            yChange = 0
        if x == 700: # borders
            xChange = -10
            yChange = 0
        if x == 10:
            xChange = 10
            yChange = 0
        if y == 500:
            yChange = -10
            xChange = 0
        if y == 10:
            exit = True
        x += xChange # continue from previous location
        y += yChange
        display.fill(black) # not rendered without update
        display.blit(bg, (0, 0))
        message("Move square in any direction...", yellow, 300, 50)
        message("Too far up exits loop...", yellow, 300, 70)
        pygame.draw.rect(display, yellow, [boxX, boxY, 20, 20])
        display.blit(star, [x, y])
        pygame.display.update()
        clock.tick(10)
    pygame.quit()
    quit()
game()
```

## 16.2.6 Collision detection

What happens when two blits collide?

```python
#collision.py
import pygame
import random
white = (255, 255, 255) # RGB values
black = (0, 0, 0)
green = (0, 255, 0)
red = (255, 0, 0)
yellow = (255, 255, 0)
blue = (0, 0, 255)
pygame.init()
display = pygame.display.set_mode((800, 600))
clock = pygame.time.Clock()
font = pygame.font.SysFont(None, 25)
bg = pygame.image.load("gimpbackground.png")
star = pygame.image.load('assortstar1.png')
def message(msg, color, posx, posy):
    mytext = font.render(msg, True, color)
    display.blit(mytext, [posx, posy])
def game():
    exit = False
    x = 300; y = 300
    xChange = 0; yChange = 0
    boxX = round(random.randrange(0, 800 - 10) / 10.0) * 10.0
    boxY = round(random.randrange(0, 600 - 10) / 10.0) * 10.0
    while not exit: # exit loop
        for event in pygame.event.get(): # event handling
            if event.type == pygame.QUIT:
                exit = True
        k = pygame.key.get_pressed()
        if k[pygame.K_LEFT]:
            xChange -= 10
        elif k[pygame.K_RIGHT]:
            xChange += 10
        elif k[pygame.K_UP]:
            yChange -= 10
        elif k[pygame.K_DOWN]:
            yChange += 10
        else:
            xChange = 0
            yChange = 0
        if x == 700: # borders
            xChange = -10
            yChange = 0
        if x == 10:
            xChange = 10
            yChange = 0
        if y == 500:
            yChange = -10
            xChange = 0
        if y == 10:
            exit = True
        x += xChange # continue from previous location
        y += yChange
        display.blit(bg, (0, 0))
        message("Move square in any direction...", yellow, 300, 50)
        pygame.draw.rect(display, yellow, [boxX, boxY, 40, 40])
        display.blit(star, [x, y])
        pygame.display.update()
        if x == boxX and y == boxY: # collision
            print("Boom!!!")
            boxX = round(random.randrange(0, 800 - 10) / 10.0) * 10.0
            boxY = round(random.randrange(0, 600 - 10) / 10.0) * 10.0
        clock.tick(10)
    pygame.quit()
    quit()
game()
```
