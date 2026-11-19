

operation.1 不过，树和旋转确实会增加开销，而且你的集合需要相当大，并且你真的需要大量的随机访问以及随机添加和删除，这可能不是理想的数据结构。

这种数据类型是另一个例子，说明你需要知道如何编写自己的数据结构。scala.collection.mutable 包包含基于数组和链表的 Buffer 实现。它不包含基于顺序统计树的实现。如果你的代码需要统一的 O(log(n)) 操作，你真的需要能够自己编写它。

## 35.4 增强空间树

二叉树不是唯一可以增强的树。你可能也有充分的理由想要增强空间树。你用来增强空间树的数据通常与普通树中的数据略有不同。例如，你可能会存储子树中点的平均位置或子树中粒子的总质量。在其他情况下，你想知道树中不同方向的极值。在我们在第 31 章中研究的碰撞情况下，树节点可以存储子树中最大速度和半径的信息，以便搜索可以使用根据局部群体属性调整的搜索半径来执行。在某个粒子碰巧移动速度异常快或明显比其他粒子大得多的情况下，这可以使事情快得多。

为了说明增强空间树，本书的最后一个示例将有所不同。我们将创建一个八叉树，旨在为碰撞或光线相交等事情提供快速计算。这棵树与我们之前的空间树在几个方面有所不同。显然，它将用一些其他数据进行增强。我们将使用 x、y 和 z 中的最小值和最大值进行增强。此外，添加到树中的对象可以放在内部节点中，而不仅仅是叶子节点。增强旨在让我们估计一个单元“何时”变得相关。2 在树上高处存储值的能力旨在让这种结构在对象大小截然不同的数据集中工作得更好。非常大的东西将能够影响比非常小的东西多得多的潜在碰撞或相交。通过将对象放置与其大小相关的树高度，我们允许搜索“早点”命中它们，并且不会让树较低级别的边界被一个大对象改变。这与放置一个几乎包含它们的节点不同。那会将任何对象（即使是小对象）如果碰巧落在边界附近，放在树的高处。

这样的树的代码如下所示。该类称为 IntersectionOctree。有一个伴生对象，定义了两个特质，任何想要使用此结构的代码都需要扩展它们。一个包含放入树中的对象所需的方法，另一个是可用于根据不同标准检查相交的类型。IntersectionOctree 上的类型参数必须继承自前者。构建八叉树时，调用代码需要提供一组对象、八叉树的中心、八叉树的大小以及分割的最小大小。这个最后的参数将防止在添加非常小的对象时树变得极深。

1 insertAll 方法是 O(m log(n))，其中 m 是正在添加的元素数量，n 是集合中的元素数量。2 “when”周围的引号表示我们想要知道一个参数的阈值，而该参数可能不是时间。

```
package scalabook.adt

import collection.mutable

class IntersectionOctree[A <: IntersectionOctree.IntersectionObject](
  objects: Seq[A], centerX: Double, centerY: Double, centerZ: Double,
  treeSize: Double, minSize: Double) {

  private class Node(val cx: Double, val cy: Double, val cz: Double, val size: Double) {
    var objs = mutable.Buffer[A]()
    var children: Array[Node] = null
    var min: Array[Double] = null
    var max: Array[Double] = null
  }

  import IntersectionOctree.ParamCalc

  def add(obj: A) {
    if (obj.size * size * 0.5 || size < minSize) objs += obj
    else {
      if (children == null) {
        val hsize = size * 0.5
        val qsize = size * 0.25
        children = Array.tabulate(8)(i =>
          new Node(cx - qsize + hsize * (i / 2), cy - qsize + hsize * ((i / 2) % 2),
            cz - qsize + hsize * (i / 4), hsize))
        children(whichChild(obj)).add(obj)
      }
    }
  }

  private def whichChild(obj: A): Int = {
    (if (obj(0) > cx) 1 else 0) + (if (obj(1) > cy) 2 else 0) + (if (obj(2) > cz) 4 else 0)
  }

  def finalizeNode {
    if (children != null) children.foreach(_.finalizeNode)
    min = (0 to 2).map(i =>
      objs.view.map(_.min(i)).min min
      (if (children == null) -1e10 else children.view.map(_.min(i)).min).toArray
    max = (0 to 2).map(i =>
      objs.view.map(_.max(i)).max max
      (if (children == null) -1e10 else children.view.map(_.max(i)).max).toArray
  }

  def findFirst(pc: ParamCalc[A]): Option[(A, Double)] = {
    val o1 = firstObj(pc)
    val o2 = firstChildObj(pc)
    (o1, o2) match {
      case (None, _) => o2
      case (_, None) => o1
      case (Some((_, p1)), Some((_, p2))) => if (p1 < p2) o1 else o2
    }
  }

  private def firstObj(pc: ParamCalc[A]): Option[(A, Double)] = {
```

```
objs.foldLeft(None: Option[(A, Double)])((opt, obj) => {
  val param = pc(obj)
  if (opt.nonEmpty && opt.get._2 < param) opt else Some(obj, param)
})
}
```

```
private def firstChildObj(pc: ParamCalc[A]): Option[(A, Double)] = {
  if (children == null) None else {
    val cparams = for (c <- children; val p = pc(c.min, c.max); if p != Double.PositiveInfinity) yield c -> p
    for (i <- 1 until cparams.length) {
      val tmp = cparams(i)
      var j = i - 1
      while (j >= 0 && cparams(j)._2 > tmp._2) {
        cparams(j + 1) = cparams(j)
        j -= 1
      }
      cparams(j + 1) = tmp
    }
    var ret: Option[(A, Double)] = None
    var i = 0
    while (i < cparams.length && (ret.isEmpty || cparams(i)._2 > ret.get._2)) {
      val opt = cparams(i)._1.findFirst(pc)
      if (opt.nonEmpty && (ret.isEmpty || opt.get._2 < ret.get._2)) ret = opt
      i += 1
    }
    ret
  }
}
```

```
private val root = new Node(centerX, centerY, centerZ, treeSize)
objects.foreach(root.add)
root.finalizeNode
```

```
def findFirst(pc: IntersectionOctree.ParamCalc[A]): Option[(A, Double)] = {
  root.findFirst(pc)
}
```

```
object IntersectionOctree {
  trait IntersectionObject extends (Int => Double) {
    def apply(dim: Int): Double
    def min(dim: Int): Double
    def max(dim: Int): Double
    def size: Double
  }
```

```
/**
 * The A => Double should calculate the intersect parameter for an object.
 * The (Array[Double], Array[Double] => Double should calculate it for a box
 * with min and max values
 *
 trait ParamCalc[A <: IntersectionOctree.IntersectionObject] extends
```

```
(A => Double) with ((Array[Double], Array[Double]) => Double)
```

树的定义方式使其具有可变的 `add` 方法。但是，在进行任何相交测试之前，必须在树上调用 `finalizeNode` 方法。按目前编写方式，所有对象都被添加，树在原始构造时完成最终处理。

`finalizeNode` 方法的任务是设置最小和最大边界。这可以在添加粒子时完成，但随后树中较高级别的节点会为每个添加的粒子检查并可能调整其值。在最后执行最终处理步骤更高效。

这可以在添加粒子时完成，但随后树中较高级别的节点会为每个添加的粒子检查并可能调整其值。在最后执行最终处理步骤更高效。

`IntersectionOctree` 中定义的唯一方法是 `findFirst`。此方法应该接受 `ParamCalc` 类型的子类型，该类型可以计算树中平面和对象的相交参数。此方法的工作在根上递归调用中完成。节点中的版本找到命中的第一个对象以及子节点中命中的第一个对象。它返回所有这些中的第一个。

树发挥作用的地方在于 `firstChildObj()`。它首先找到每个子节点边界的相交参数。这些节点可以重叠。如果任何节点未相交，则根本不会考虑它们。相交的节点按相交参数使用插入排序进行排序。这是一种“较差”的排序可以提供更好性能的情况。项目永远不会超过八个，因此常规阶数分析没有意义。排序后，代码按顺序遍历它们，对每个调用 `findFirst`。这是在 `while` 循环中完成的，以便如果找到比与边界区域相交更早的相交，可以停止。这里的想法是，如果某物被命中的参数甚至低于进入边界框，那么该边界框中的任何东西都不可能早于已经找到的东西。这种工作方式下，递归首先由从未命中的框剪枝，其次由在更近的框中有东西之后才命中的框剪枝。对于大型数据集，这可以大幅减少总工作量。

要使此树有用，需要定义两种类型。这些类型将取决于你想要解决的问题。可以使用它进行碰撞查找，但使用一种不查找第一个相交，而是查找直到某个时间的所有相交的方法可能更好。真正需要第一个相交的问题是光线追踪。以下是可与树一起使用的光线和球体的实现。这是测试该数据结构所使用的代码。

```
case class Ray(p0: Array[Double], d: Array[Double]) extends
  IntersectionOctree.ParamCalc[Sphere] {
  def apply(s: Sphere): Double = {
    val dist = (p0 zip s.c).map { t => t._1 - t._2 }
    val a = d(0) * d(0) + d(1) * d(1) + d(2) * d(2)
    val b = 2 * (d(0) * dist(0) + d(1) * dist(1) + d(2) * dist(2))
    val c = (dist(0) * dist(0) + dist(1) * dist(1) + dist(2) * dist(2)) - s.rad * s.rad
    val root = b * b - 4 * a * c
    if (root < 0) Double.PositiveInfinity
    else (-b - math.sqrt(root)) / (2 * a)
  }
}
```

```
def apply(min: Array[Double], max: Array[Double]): Double = {
  if ((p0, min, max).zipped.forall((p, l, h) => p > l && p < h)) 0.0 else {
    val minp = (0 to 2).map(i => (min(i) - p0(i)) / d(i))
    val maxp = (0 to 2).map(i => (max(i) - p0(i)) / d(i))
    var ret = Double.PositiveInfinity
    for (i <- 0 to 2) {
```

