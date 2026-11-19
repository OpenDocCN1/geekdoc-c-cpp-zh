```
val speed = if(inMud(player.x, player.y)) 1 else 3
if(leftPressed) player = player.copy(x = player.x-speed)
if(rightPressed) player = player.copy(x = player.x+speed)
if(upPressed) player = player.copy(y = player.y-speed)
if(downPressed) player = player.copy(y = player.y+speed)

enemies = for(e <- enemies; if e.time+enemyLifespan>currentTime) yield {
  val speed = if(inMud(e.x,e.y)) 1 else 4
  val dx = if(e.x>player.x) speed else if(e.x<player.x) -speed else 0
  val dy = if(e.y>player.y) speed else if(e.y<player.y) -speed else 0
  e.copy(x = e.x+dx+util.Random.nextInt(5)-2,
         y = e.y+dy+util.Random.nextInt(5)-2)
}

for(i <- 0 until PanelSize; j <- 0 until PanelSize) {
  val argb = puddleImage.getRGB(i,j)
  val alpha = argb >>> 24
  if(alpha>0) puddleImage.setRGB(i,j,(argb & 0xffffff) | ((alpha-1) << 24))
}

currentTime += 1
if(currentTime%regenDelay==0) {
  val cx = util.Random.nextInt(2)
  val cy = util.Random.nextInt(PanelSize-10)
  enemies ::= Enemy(10+cx*(PanelSize-20), cy, currentTime)
  if(regenDelay>10) regenDelay -= 1
  if(math.random<0.1) enemyLifespan += 1
}
panel.repaint()
})

val frame = new MainFrame {
  title = "Puddle Dash"
  contents = panel
  menuBar = new MenuBar {
    contents ++= new Menu("File") {
      contents += new MenuItem(Action("Start")(timer.start))
      contents ++= new Separator
      contents += new MenuItem(Action("Exit")(sys.exit(0)))
    }
  }
}

frame.visible = true
panel.requestFocus
```

There are effectively four broad sections to this code. At the top are various variable declarations. This is followed by the definition of a Panel, followed by a Timer, and finally a MainFrame. With the variables are declarations of two case classes called Enemy and Player. The enemies are stored in a List and there is a single player variable. There are also variables that keep track of what arrow keys are being held down. This allows the movement to be done by the Timer code, not the event handling. That allows us to control the relative speed of the player and the enemies. To make the game interesting, the player