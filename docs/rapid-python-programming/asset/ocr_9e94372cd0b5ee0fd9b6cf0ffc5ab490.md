```
message("Wellcome!!!", black,300,300 )
message("Press 'c' to continue or 'q' to Quit",black,300,400)
pygame.display.update()
clock.tick(15)
def message(msg,color,posx,posy):
    mytext=font.render(msg,True,color)
    display.blit(mytext,[posx,posy])
def game():
    exit=False
    over=False
    x=300; y=300
    xChange=0; yChange=0
    while not exit: # exit loop
    while over == True: # over loop
    display.fill(blue)
    message("Game over 'c' to continue 'q' to quit", yellow, 300,300)
    pygame.display.update()
    for event in pygame.event.get():
        if event.type==pygame.QUIT:
        over=False
        exit=True
        if event.type == pygame.KEYDOWN:
        if event.key == pygame.K_q:
        exit = True
        over = False
        if event.key == pygame.K_c:
        game()
    for event in pygame.event.get(): # event handling
    if event.type==pygame.QUIT:
    exit=True
    k=pygame.key.get_pressed()
    if k[pygame.K_LEFT]:
    xChange=-10
    elif k[pygame.K_RIGHT]:
    xChange+=10
    elif k[pygame.K_UP]:
    yChange-=10
```