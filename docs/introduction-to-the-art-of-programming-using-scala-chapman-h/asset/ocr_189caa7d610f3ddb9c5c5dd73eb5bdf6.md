![](bbox=[0.265, 0.065, 0.735, 0.39])

FIGURE 31.2: This is a quadtree with a number of non-uniformly distributed points to illustrate how the space is partitioned. For this example, each node is only allowed to hold a single point. The key advantage of the tree-based approach is that the resolution does not have to be uniform. Higher-density regions can divide the space much more finely.

```
} extends NeighborVisitor[A](2) {

private class Node(val cx:Double, val cy:Double, val size:Double)
private class LNode(x:Double, y:Double, s:Double, val pnts:IndexedSeq[Int])
  extends Node(x,y,s)
private class INode(x:Double, y:Double, s:Double, pnts:IndexedSeq[Int]) extends
  Node(x,y,s) {
  val children: Array[Node] = pnts
  val groups = pnts.groupBy(pn => childNum(pn(0),pn(1)))
  val hs = s*0.5
  val qs = s*0.25
  val ox = cx-qs
  val oy = cy-qs
  Array.tabulate(4)(i => makeChild(ox+hs*(i/2),oy+hs*(i/2),hs,
    if(groups.contains(i)) groups(i) else IndexedSeq[Int]()))
  }

  def makeChild(x:Double, y:Double, s:Double, pnts:IndexedSeq[Int]):Node =
    if(pnts.length==maxPoints) new INode(x,y,s,pnts)
    else new LNode(x,y,s,pnts)
  def childNum(x:Double, y:Double):Int = (if(x<cx) 1 else 0)+(if(y<cy) 2 else 0)
}
```

```
private val maxPoints = 1
private val root = {
  val minx = p.foldLeft(1e100)((mx,pnt) => pnt(0) min mx)
  val maxx = p.foldLeft(-1e100)((mx,pnt) => pnt(0) max mx)
```