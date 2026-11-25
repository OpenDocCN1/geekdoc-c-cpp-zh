```
```python
if event.type==pygame.QUIT:
    exit=True
k=pygame.key.get_pressed()
if k[pygame.K_LEFT]:
    xChange-=10
elif k[pygame.K_RIGHT]:
    xChange+=10
elif k[pygame.K_UP]:
    yChange-=10
elif k[pygame.K_DOWN]:
    yChange+=10
else:
    xChange=0
    yChange=0
if x==700: # borders
    xChange=-10; yChange=0
if x==10:
    xChange=10; yChange=0
if y==500:
    yChange=-10; xChange=0
if y==10:
    exit=True
x += xChange # continue from previous location
y += yChange
display.blit(bg,(0,0))
message("Move square in any direction...", yellow, 300,50)
pygame.draw.rect(display,yellow,[boxX,boxY,40,40])
display.blit(star,[x,y]) pygame.display.update()
if x== boxX and y==boxY: #collision
    print("Boom!!!")
    boxX=round(random.randrange(0,800-10) /10.0) *10.0
    boxY=round(random.randrange(0,600-10) /10.0) *10.0
clock.tick(10)
pygame.quit()
quit()
game()
```
```