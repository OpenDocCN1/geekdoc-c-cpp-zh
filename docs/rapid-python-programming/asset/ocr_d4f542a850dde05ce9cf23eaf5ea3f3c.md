Results: You can move your rectangle keys left and right. If you duplicated the steps for 'y', the new rectangle will move in all directions. Now we implement 'xChange' and 'yChange' to prevent values of 'x' and 'y' from going beyond the borders. Before we test this, let's first make a few adjustments for continuous motion. The example below will go beyond the borders.

Example: This allows you to move the rectangle in any direction. The position of (x,y) correspond to Cartesian coordinate system starting in the top left corner of your monitor.

```
```python
#pygameEvent2.py
import pygame
white=(255,255,255) # RGB values
black=(0,0,0)
pygame.init()
display=pygame.display.set_mode((800,600))
x=300; y=300
xChange=0; yChange=0
clock = pygame.time.Clock()
while 1:
    for event in pygame.event.get(): # event handling
        if event.type==pygame.KEYDOWN:
            if event.key == pygame.K_LEFT:
                xChange = -10
                yChange = 0 # comment out for diagonal
            elif event.key == pygame.K_RIGHT:
```
```