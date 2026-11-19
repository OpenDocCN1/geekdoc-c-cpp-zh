```
private var transformType: DrawTransform.TransformType.Value =
DrawTransform.TransformType.Translate,
private val transformValue: Array[Double] = Array.fill(3)(0.0)
) extends Drawable {
private val subnodes = mutable.Buffer[Drawable]()
@transient private var propPanel: Component = null
import DrawTransform.TransformType._
...
```

```
def toXML : xml.Node =
<drawTransform type={transformType.id.toString}>
values={transformValue.mkString(":")}>
{subnodes.map(_.toXML)}
</DrawTransform>
```

```
private def buildTransform: AffineTransform = transformType match {
case Translate =>
AffineTransform.getTranslateInstance(transformValue(0), transformValue(1))
case Rotate =>
AffineTransform.getRotateInstance(transformValue(0), transformValue(1),
transformValue(2))
case Scale =>
AffineTransform.getScaleInstance(transformValue(0), transformValue(1))
case Shear =>
AffineTransform.getShearInstance(transformValue(0), transformValue(1))
}
```

```
...
def drawing=(d: Drawing) {
iDrawing = d
subnodes.foreach(_.drawing=d)
}
```

```
...
}
object DrawTransform {
object TransformType extends Enumeration {
val Translate, Rotate, Scale, Shear = Value
}
```

```
def makeDrawable(p: DrawTransform.xml.Node): Drawable = {
xml.label match {
case "drawTransform" => DrawTransform(p, cxml)
case "drawRectangle" => DrawRectangle(p, cxml)
case "drawEllipse" => DrawEllipse(p, cxml)
case "drawMandelbrot" => DrawMandelbrot(p, cxml)
case "drawBouncingBalls" => DrawBouncingBalls(p, cxml)
case _ => throw new IllegalArgumentException("XML contains unknown type:
"+cxml)
}
}
```