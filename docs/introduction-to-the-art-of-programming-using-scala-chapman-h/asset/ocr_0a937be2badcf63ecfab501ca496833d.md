```
g.setTransform(oldTrans)

private def buildTransform:AffineTransform = transformType match {
  case Translate =>
    AffineTransform.getTranslateInstance(transformValue(0),transformValue(1))
  case Rotate =>
    AffineTransform.getRotateInstance(transformValue(0),transformValue(1),transformValue(2)
  case Scale =>
    AffineTransform.getScaleInstance(transformValue(0),transformValue(1))
  case Shear =>
    AffineTransform.getShearInstance(transformValue(0),transformValue(1))
}
```

```
/**
 * Returns a GUI element for setting parameters.
 * If this method is called multiple times, the same object will be returned.
 * @return a Component that can be added to a Swing GUI.
 */
```

```
def propertiesPanel() : Component = {
  if(propPanel == null) {
    propPanel = new BorderPanel {
      layout += new GridPanel(transformValue.length+1, 1) {
        contents += new ComboBox(TransformType.values.toSeq) {
          listenTo(selection)
          reactions += { case e => if(selection.item!=null)
            transformType=selection.item }
        }
        for(i <- transformValue.indices) {
          val textField = new TextField(transformValue(i).toString) {
            listenTo(this)
            reactions += { case e:EditDone => transformValue(i)=text.toDouble }
          }
          contents += textField
        }
      } -> BorderPanel.Position.North
    }
  }
  propPanel
}
```

```
/**
 * Returns an object that can be used to run through the children.
 * @return a java.util.Enumeration object for the subnodes.
 */
```

```
def children : java.util.Enumeration[Drawable] = new
  java.util.Enumeration[Drawable] {
    val iter = subnodes.iterator
    def hasMoreElements() = iter.hasNext
    def nextElement() = iter.next
  }
```

```
/**
```