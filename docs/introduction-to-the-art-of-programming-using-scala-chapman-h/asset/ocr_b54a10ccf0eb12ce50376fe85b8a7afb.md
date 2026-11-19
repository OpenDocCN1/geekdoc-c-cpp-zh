```
})
drawPanel.repaint
tree.getModel match {
  case m:javax.swing.tree.DefaultTreeModel => m.reload
  case _ =>
}
}
}
```

```
private def remove(d:Drawable) {
  assert(d!=null)
  if(d.getParent!=null) {
    d.getParent.removeChild(d)
    drawPanel.repaint
    tree.getModel match {
      case m:javax.swing.tree.DefaultTreeModel => m.reload
      case _ =>
    }
  }
}
```

```
private class DrawPanel extends Panel {
  override def paint(g:Graphics2D) {
    g.setPaint(java.awt.Color.white)
    g.fillRect(0,0,size.width,size.height)
    root.draw(g)
  }
}
```

The executeOnSelection method was added because adding, removing, and selecting all require finding the current selection and acting upon it. It was moved to a method to prevent duplication. The addTo and remove methods were added because they are longer and it improves the code structure to not have them nested deeply in function literals. In addition, addTo is called in two places so having the method prevents code duplication.

If you put this code into Eclipse or try to compile it, you will find that there are errors in both addTo and remove. These errors occur because the getParent method returns the type TreeNode, which does not have removeChild or addChild methods. This error might confuse you given that the DrawRectangle and DrawLeaf types both say they return DrawTransform from getParent and it does have those methods. The root of the problem is that the value passed into both of these methods is declared to be a Drawable and the getParent method has not been defined in Drawable so it automatically gets what was in TreeNode. To fix this, we need to add the following line of code to Drawable.

```
override def getParent : DrawTransform
```

Note that just because every subtype of Drawable that we had made returned a DrawTransform does not make it safe to assume that all subtypes will. Without this line of code, we could easily have created some other class that inherits directly from Drawable that returns some other type of TreeNode from getParent. This line of code is required to make it so that any attempt to do that results in a syntax error.

Enter the code that has been built to this point, or pull it down from the book's website, and run it. Play with it to see what it does and go through it closely to see how it works. There are things that are missing and behaviors that we probably do not want. This project