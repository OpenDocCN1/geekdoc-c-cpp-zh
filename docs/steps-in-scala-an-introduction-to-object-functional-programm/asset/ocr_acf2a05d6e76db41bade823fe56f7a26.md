and ending points, respectively. There is also a variable that holds the current x-coordinate of the yellow bullet. The code that follows is the body of method paintComponent:

```
g.setColor(java.awt.Color.black)
g.drawLine(dotAx,dotAy,dotBx,dotBy)
g.setColor(java.awt.Color.yellow)
g.fillOval(currentX,currentY-7,15,15)
```

As should be obvious, the method draws a black line and then a yellow bullet. In other words, the line is drawn every time the bullet changes position. Figure 7.5 shows the definitions of methods start and stop. Method run, which is shown in Figure 7.6, is actually the one that controls the animation.

Method run checks whether the thread is alive and if it is, it paints the bullet and then computes the next position of the bullet. By increasing or decreasing the time the thread sleeps, the animation becomes slower or faster, respectively.

| override def start: Unit = if (T == null) { T = new Thread(this) T.start } | override def stop: Unit = if (T != null) T = null |
|---|---|

Figure 7.5 Methods start and stop of the applet shown in Figure 7.4.

```
override def run(): Unit = {
while ( T != null ) {
canvas.repaint
if (currentX == 0)
dir = 1
else if (currentX == dotBx)
dir = -1
currentX += dir * interval
try {
Thread.sleep(50)
} catch {
case ex : InterruptedException => return
}
}
}
```

Figure 7.6 Method run of the applet shown in Figure 7.4.