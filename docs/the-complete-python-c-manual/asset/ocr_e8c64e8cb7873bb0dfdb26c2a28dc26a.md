# Pygame Module

We've had a brief look at the Pygame module already but there's a lot more to it that needs exploring. Pygame was developed to help Python programmers create either graphical or text-based games.

# PYGAMING

Pygame isn't an inherent module to Python but those using the Raspberry Pi will already have it installed. Everyone else will need to use: pip install pygame from the command prompt.

**STEP 1** Naturally you need to load up the Pygame modules into memory before you're able to utilise them. Once that's done Pygame requires the user to initialise it prior to any of the functions being used:

```
import pygame
pygame.init()
```

![](bbox=[0.06, 0.455, 0.48, 0.64])

**STEP 3** Sadly you can't close the newly created Pygame window without closing the Python IDLE Shell, which isn't very practical. For this reason, you need to work in the editor (New > File) and create a True/False while loop:

```
import pygame
from pygame.locals import *
pygame.init()
gamewindow=pygame.display.set_mode((800,600))
pygame.display.set_caption("Adventure Game")
running=True
while running:
for event in pygame.event.get():
if event.type==QUIT:
running=False
pygame.quit()
```

![](bbox=[0.5, 0.59, 0.93, 0.94])

**STEP 2** Let's create a simple game ready window, and give it a title:

```
gamewindow=pygame.display.set_mode((800,600))
pygame.display.set_caption("Adventure Game")
```

You can see that after the first line is entered, you need to click back into the IDLE Shell to continue entering code; also, you can change the title of the window to anything you like.

![](bbox=[0.06, 0.775, 0.48, 0.94])