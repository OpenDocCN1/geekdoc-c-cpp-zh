# STEP 9

You can now implement a few additions and utilise some previous tutorial code. The new elements are the Subprocess module, of which one function allows us to launch a second Python script from within another; and we're going to create a New File called pygamext.py:

+   * pygame.display.flip()
+   * clock.tick(60)
+   * continue
+   * break
+   * pygame.quit()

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

![](bbox=[0.433, 0.215, 0.933, 0.613])

# STEP 10

When you run this code it will display a long, narrow Pygame window with the intro text scrolling to the right. After a pause of ten seconds, it then launches the main game Python script where you can move the warrior sprite around. Overall the effect is quite good but there's always room for improvement.

![](bbox=[0.506, 0.723, 0.933, 0.943])