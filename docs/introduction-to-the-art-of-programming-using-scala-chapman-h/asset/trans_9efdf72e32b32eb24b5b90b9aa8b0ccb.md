

```scala
timer.stop()
button.text = "Start"
}
contents += button
} -> BorderPanel.Position.North
}
propPanel
```

```scala
override def toString = "Bouncing Balls"

def toXML : xml.Node =
<drawBouncingBalls>
{balls.map(_.toXML)}
</drawBouncingBalls>
```

```scala
private def collisionTime(b1: DrawBouncingBalls.Ball, b2: DrawBouncingBalls.Ball): Double = {
val (sx1, sy1) = (b1.x - b1.vx * b1.time, b1.y - b1.vy * b1.time)
val (sx2, sy2) = (b2.x - b2.vx * b2.time, b2.y - b2.vy * b2.time)
val radSum = b1.size + b2.size
val (dx, dy) = (sx1 - sx2, sy1 - sy2)
val (dvx, dvy) = (b1.vx - b2.vx, b1.vy - b2.vy)
val c = dx * dx + dy * dy - radSum * radSum
val b = 2 * (dx * dvx + dy * dvy)
val a = dvx * dvx + dvy * dvy
val root = b * b - 4 * a * c
if (root < 0) {
-1.0
} else {
(-b - math.sqrt(root)) / (2 * a)
}
}
```

```scala
private def findEventsFor(i: Int, against: Seq[Int], curTime: Double) {
for (j <- against) {
val t = collisionTime(workCopy(i), workCopy(j))
if (t < curTime && t < 1.0) {
pq.enqueue(new BallBallColl(t, i, j))
}
}
}
```

```scala
for ((tfunc, bfunc) <- DrawBouncingBalls.wallInfo) {
val t = tfunc(workCopy(i))
if (t >= curTime && t < 1.0) {
pq.enqueue(new BallWallColl(t, i, bfunc))
}
}
```

```scala
private trait CollEvent {
def time: Double
def handle: Unit
}
```

```scala
private class BallBallColl(val time: Double, val b1: Int, val b2: Int) extends
  CollEvent {
  def handle {
    val ball1 = workCopy(b1).advanceTo(time)
    val ball2 = workCopy(b2).advanceTo(time)
    val m1 = ball1.size * ball1.size * ball1.size
    val m2 = ball2.size * ball2.size * ball2.size
    val cmvx = (ball1.vx * m1 + ball2.vx * m2) / (m1 + m2)
    val cmvy = (ball1.vy * m1 + ball2.vy * m2) / (m1 + m2)
    val dx = ball1.x - ball2.x
    val dy = ball1.y - ball2.y
    val dist = math.sqrt(dx * dx + dy * dy)
    if (dist * 1.01 < (ball1.size + ball2.size)) {
      println("Warning: collision with big separation. " + b1 + " " + b2 + " " + dist)
    }
    if (dist < 0.99 * (ball1.size + ball2.size)) {
      println("Warning: collision with little separation. " + b1 + " " + b2 + " " + dist)
    }
    val v1 = ball1.vx - cmvx
    val vy1 = ball1.vy - cmvy
    val nx = dx / dist
    val ny = dy / dist
    val mag = nx * v1 + ny * vy1
    workCopy(b1) = ball1.copy(vx = ball1.vx - 1.9 * mag * nx, vy = ball1.vy - 1.9 * mag * ny)
    workCopy(b2) = ball2.copy(vx = ball2.vx + 1.9 * mag * nx * m1 / m2, vy =
      ball2.vy + 1.9 * mag * ny * m1 / m2)
    pq.removeMatches(_ match {
      case bc: BallBallColl => bc.b1 == b1 || bc.b2 == b1 || bc.b1 == b2 ||
        bc.b2 == b2
      case bc: BallWallColl => bc.b == b1 || bc.b == b2
      case _ => false
    })
    val others = workCopy.indices.filter(b => b != b1 && b != b2)
    findEventsFor(b1, others, time)
    findEventsFor(b2, others, time)
  }
}
```

```scala
private class BallWallColl(val time: Double, val b: Int, val
  newDir: (Double, Double, Double, Double) => (Double, Double)) extends CollEvent {
  def handle {
    val ball = workCopy(b)
    val nx = ball.x + (time - ball.time) * ball.vx
    val ny = ball.y + (time - ball.time) * ball.vy
    val (nvx, nvy) = newDir(ball.x, ball.y, ball.vx, ball.vy)
    workCopy(b) = DrawBouncingBalls.Ball(nx, ny, nvx, nvy, ball.size, time)
    pq.removeMatches(_ match {
      case bc: BallBallColl => bc.b1 == b || bc.b2 == b
      case bc: BallWallColl => bc.b == b
      case _ => false
    })
    findEventsFor(b, workCopy.indices.filter(_ != b), time)
  }
}
```

```scala
object DrawBouncingBalls {
def apply(p: DrawTransform, data: xml.Node) = {
new DrawBouncingBalls(p, Vector((data \ "ball").map(bxml => {
val x = (bxml \ "@x").text.toDouble
val y = (bxml \ "@y").text.toDouble
val vx = (bxml \ "@vx").text.toDouble
val vy = (bxml \ "@vy").text.toDouble
val size = (bxml \ "@size").text.toDouble
Ball(x, y, vx, vy, size, 0.0)
}):_*)
})
}
def apply(p: DrawTransform, minSize: Double = 0.01, maxSize: Double = 0.05) = {
new DrawBouncingBalls(p, Vector.fill(20) {
val size = minSize + math.random * (maxSize - minSize)
Ball(size * math.random * (1 - 2 * size), size * math.random * (1 - 2 * size),
(math.random - 0.5) * 0.02, (math.random - 0.5) * 0.02, size, 0.0)
})
}
}
```

```scala
case class Ball(x: Double, y: Double, vx: Double, vy: Double, size: Double, time: Double) {
def toXML = <ball x={x.toString} y={y.toString}
vx={vx.toString} vy={vy.toString} size={size.toString}/>
def advanceTo(t: Double) = {
val dt = t - time
copy(x = x + vx * dt, y = y + vy * dt, time = t)
}
}
```

```scala
private val wallInfoSeq = Seq[(Ball => Double, (Double, Double, Double, Double) => (Double, Double))](
(b => if (b.vx < 0) b.time - (b.x - b.size) / b.vx else -1, (x, y, vx, vy) =>
  (vx.abs, vy)),
(b => if (b.vx > 0) b.time + (1 - b.x - b.size) / b.vx else -1, (x, y, vx, vy) =>
  (vx.abs, vy)),
(b => if (b.vy < 0) b.time - (b.y - b.size) / b.vy else -1, (x, y, vx, vy) =>
  (vx, vy.abs)),
(b => if (b.vy > 0) b.time + (1 - b.y - b.size) / b.vy else -1, (x, y, vx, vy) =>
  (vx, -vy.abs)))
}
```

最显著的变化体现在顶部，包括两个新的类级变量以及对计时器代码的修改。新的类级变量是一个用于在处理过程中镜像向量的数组，以及一个保存名为 CollEvent 的类型的优先队列，CollEvent 是代码中稍后声明的一个特质。

计时器代码会检查这两个变量是否为 null，如果是则创建它们。这必须为序列化目的而完成。逻辑的主要变化发生在计时器的动作中。workCopy 变量被初始化为带有应用重力的球体副本。然后，对于每个球体，会查找相对于数组中其后所有球体在下一个时间单位内发生的所有事件。只检查列表中后面粒子的条件防止我们重复发现碰撞。然后，只要优先队列不为空，我们就取出下一个事件并处理它。接着，球体被复制到将用于绘制的 Vector 中。绘制、制作属性和生成 XML 的代码保持不变。

在 toXML 方法之后，主类中添加了许多新方法和类。第一个是一个接受两个 Ball 对象并返回它们碰撞时间的方法。该方法假设球体沿直线运动，因此它们之间距离的平方是时间的二次函数。我们只需求出它们距离等于半径之和的时间点。每个粒子都会记录步骤中的“时间”，因此必须考虑这一点。如果没有碰撞，该方法返回 -1.0。否则，它返回较小的根，因为那是粒子相撞的时间。另一个根是如果粒子互相穿过时它们分离的时间。这里你可以看到求解二次方程系数的数学公式。

```
d^2(t) = ((x_1 + vx_1 * t) - (x_2 + vx_2 * t))^2 + ((y_1 + vy_1 * t) - (y_2 + vy_2 * t))^2
= (\Delta x + \Delta vx * t)^2 + (\Delta y + \Delta vy * t)^2
= \Delta x^2 + \Delta y^2 + 2(\Delta x \Delta vx + \Delta y \Delta vy)t + (\Delta vx^2 + \Delta vy^2)t^2
```

当粒子运动比直线更复杂时，需要更复杂的代码来查找碰撞时间，因为通常不像这种情况那样存在闭式解。

在查找碰撞时间的方法之后，是一个查找特定粒子在当前时间之后与其他粒子集合及墙壁之间所有事件的方法。代码的设置方式使得处理粒子和墙壁的结构非常相似。我们遍历要检查的对象，计算事件时间，如果该事件时间落在当前步骤的有效范围内，则将其添加到队列中。我们稍后将回头介绍墙壁代码是如何以这种方式编写的。

此模拟有两种碰撞类型，它们是 CollEvent 特质的子类型。它们是 BallBallColl 和 BallWallColl。每种都知道事件发生的时间，并包含处理事件的代码。墙壁类更简单，值得查看以了解发生了什么。首先找到事件发生时球体的位置。然后调用在构建事件时传入的一个函数，该函数接受球体的位置和速度并返回一个新速度。该新速度和位置用于构建一个新的球体对象，并存储在数组中替换旧对象。然后移除涉及该球体的未来事件并查找新事件。

球对球碰撞的代码做的是同样的事情，但针对两个球体，并且涉及处理该类型碰撞的更多数学。除非你想了解，否则理解这些数学并不重要。它首先计算球体的相对质量，然后找到两个球体的质心速度。2 该代码将距离与半径之和进行比较，如果不够接近预期值，则打印错误消息。这段代码对于确保一切正常工作非常有帮助，虽然在最终代码中从技术上讲不需要，但保留它可以帮助防止未来修改时出现问题。每个粒子的速度修改计算为沿分隔粒子的直线的速度投影的倍数。在此代码中，使用常数 1.9 以产生一些能量损失。完美碰撞将使用 2.0 的值。不幸的是，此代码的重力积分不保持能量，因此让碰撞稍微阻尼系统是有帮助的。3

2 在质心参考系中计算碰撞要容易得多。在这个运动参考系中，就好像每个球都撞上了一面静止的墙壁。

3 此代码在步骤开始时对每个粒子应用完全的向下加速度。如果粒子在步骤过程中反转垂直方向，重力的影响本应被反转。但这里并非如此，因此粒子每次从底部反弹都可能获得能量。

