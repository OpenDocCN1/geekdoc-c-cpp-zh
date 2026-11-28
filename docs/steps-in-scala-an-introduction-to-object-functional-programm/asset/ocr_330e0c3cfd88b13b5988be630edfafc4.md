```
}
contents = canvas
}
```

Here ComponentResized is cached when the applet or, more generally, a component is resized. The only argument is the component that is resized. Other such events are described by the classes ComponentHidden, ComponentMoved, and ComponentRemoved. The code that follows is the body of method paintComponent:

```
var newSize: java.awt.Dimension = getSize()
if (oldSize == newSize) (// Erase old box
    g.setColor(getBackground())
    g.drawRect(mx, my, (oldSize.width / 10) - 1,
        (oldSize.height / 10) - 1)
}
else {
    oldSize = newSize
    g.clearRect(0, 0, oldSize.width, oldSize.height)
}
// Calculate new position
mx = rnd.nextInt(999) %
    (oldSize.width - (oldSize.width / 10))
my = rnd.nextInt(999) %
    (oldSize.height - (oldSize.height / 10))
g.setColor(java.awt.Color.black)
g.drawRect(0, 0, oldSize.width - 1, oldSize.height - 1)
g.drawRect(mx, my, (oldSize.width / 10) - 1,
    (oldSize.height / 10) - 1)
```

Method getBackground of class java.awt.Component gets the background color of a component. The code above erases the old square and redraws a new one in a new random position. The code that follows is executed every time the mouse button is pressed:

```
var x = p.x
var y = p.y
requestFocus
//determine if hit
if (mx < x && x < mx + getSize().width / 10 - 1 &&
```