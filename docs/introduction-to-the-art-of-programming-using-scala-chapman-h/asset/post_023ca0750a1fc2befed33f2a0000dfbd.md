
```
}
}
}
```

```
object DrawGraph {
def apply(p: DrawTransform) = new DrawGraph(p, List(new
Point2D.Double(100,100)), List(), -1)

def apply(p: DrawTransform, n:xml.Node) = {
val end = (n \\ "GenTrans").text.toInt
val pnts = (n \\ "node").map(pn => {
val x = (pn \\ "@x").text.toDouble
val y = (pn \\ "@y").text.toDouble
new Point2D.Double(x,y)
})

val edges = (n \\ "edge").map(en => {
val from = (en \\ "from").text.toInt
val to = (en \\ "to").text.toInt
val weight = (en \\ "weight").text.toInt
(from,to,weight)
})

new DrawGraph(p, pnts, edges, end)
}
```

```
private class Node(var x:Double, var y:Double) extends Serializable {
var edges = List[Edge]()
}
```

```
private class Edge(var from:Node, val to:Node, val weight:Int) extends Serializable
{
def sameAs(e:Edge):Boolean = {
weight==e.weight && ((from==e.from && to==e.to) || (from==e.to && to==e.from))
}
}
```

In general, the edges in graphs can be directed so that they only go from one node to another, and not back. The way we store the nodes in the example would allow that flexibility, but the code maintains two-way linkages so that the user interface does not have to be able to distinguish two connections between the same two nodes.

The similarity to the DrawMaze type should enable you to read most of this code fairly easily. You should put this into your project, add appropriate code to Drawing and DrawTransform to handle adding this type and loading it from XML, then play with it for a while. The main aspect that we want to focus on here are the two methods that recursively run through the graph as some of the project options include adding similar functionality to your code.

The first method simply checks if the end node can be reached from the one that you click on. This method uses a mutable set to keep track of the nodes that have been visited. This set serves the purpose of “breadcrumbs” in this algorithm. The use of a Set type is for the purposes of efficiency. Having the set be mutable gives us a behavior like an algorithm that does not pick back up the breadcrumbs. This is fine here because we only want to know if a node can be reached. We are completely unconcerned with the path that is taken.

```
private def canReach(n:Node,visited:mutable.Set[Node]):Boolean = {
  if(n==endNode) true
  else if(visited(n)) false
  else {
    visited += n
    n.edges.exists(e => canReach(e.to,visited))
  }
}
```

The base cases are reaching the end node and hitting a node that has already been visited. Each time a node is visited, that node is added into the set. The recursion occurs in a call to `exists` on the edges coming out of the current node. The `exists` method is ideal for us because it will stop execution if any of the elements that are run through produce a value true. So if the first edge from a node manages to reach the end, none of the other edges need to be taken.

The second method is another shortest path algorithm, but this time on a weighted graph instead of a maze. Here again a set is passed in to keep track of the visited elements. In this case, it is immutable because the path is significant and we need to pick up the breadcrumbs. This method also has a significantly more complex return type. It is `Option[(Int,Set[Node])]`. The `Option` part indicates that it is possible that there is no solution. This would be the case if the end were not reachable from the selected start node. This approach is generally preferred over using `null` to indicate that nothing worked. The `Int` is the length of the path, and the `Set[Node]` is all the nodes that were visited on the path that was found. This technically is not the same as returning a path, but it provides enough information that the user can easily figure out the path taken in most situations. It was also easy to build as we are keeping track of the visited nodes using immutable sets anyway.

```
private def shortestPath(n:Node,visited:Set[Node]):Option[(Int,Set[Node])] = {
  if(n==endNode) Some(0 -> visited)
  else if(visited(n)) None
  else {
    val newVisited = visited+n
    n.edges.foldLeft(None:Option[(Int,Set[Node])])((last,e) => {
      (last,shortestPath(e.to,newVisited)) match {
        case (None,Some((len,v))) => Some((len+e.weight,v))
        case (_,None) => last
        case (Some((len1,_)), Some((len2,v))) => if(len1<len2+e.weight) last
          else Some(len2+e.weight,v)
      }
    })
  }
}
```

The base cases here are the same as for the reachable method. They simply return slightly different values. The recursive case is also a bit longer to deal with the different options. It uses a fold to compile an answer, running through the different edges out of the current node. The fold starts with a value of `None` specifying the appropriate type. The function in the fold does a match on the incoming value and the recursive call of the current edge. When there is a `None`, the other value is used. If both of the values are a `Some`, a pattern is used to pull out the length so the shorter one can be returned. The pattern for the match here display the use of `_` to produce names for the minimum number of values.

This shortest path solution for the graph is just like the original solution to the maze and has the same pitfalls in that it can take exponentially long for large graphs. Here again, there are alternate approaches that can produce superior performance. Graphs can be used to represent many different systems and algorithms on them are a significant concept that you should see much more of during your computing career.

## 28.4 Divide and Conquer

One standard problem-solving technique that uses recursion is the divide and conquer approach. The idea is to take a big problem, and cut it into two or more smaller pieces, solve those pieces, then combine the results into a complete solution. This is similar to the idea behind problem decomposition that we first talked about in chapter 5. The standard approach to solving hard problems is that they should be broken down into easier problems. It is an essential aspect of programming, as programs can be arbitrarily complex. A similar approach can be used in programs to solve problems.

Divide and conquer is recursive, because the function that solves the whole problem is used to solve the pieces as well. The base case is whenever you get down to a size that you can solve without breaking it down. Often this has you go all the way down to the point of being trivial. The recursion moves toward the base case as each recursive call is on a smaller problem than what you started with. We will explore several different examples of divide and conquer algorithms to see how this approach works.

The first examples of divide and conquer that we will consider are sorting algorithms that we looked at briefly in chapter 15, `mergesort` and `quicksort`. Both of these sorts work by taking a sequence of numbers and breaking it into two pieces that are handled recursively. The default base case is a single element as an array with one element is always properly sorted. However, it can be more efficient to stop the recursion at some larger number of elements and switch to one of the sorts that we have explored previously to finish off the smaller segments.

### 28.4.1 Merge Sort

Merge sort works by recursively dividing the array in two equal parts⁴ and recursively calls on those two parts. The real work in a merge sort happens as the code pops back up the call stack and the sorted subsections are merged together. One of the key advantages of a merge sort is that it is remarkably stable in how much work it does. It always divides down the middle so the recursion always goes log₂(n) levels deep. The merge operation for two lists of n/2 elements requires n - 1 comparisons and n memory moves. Given this, a merge sort will always scale as O(n log₂(n)), regardless of the form of the input.

The primary disadvantage of a merge sort is that it can not be done in-place. This is because you can not merge an array with two halves that are independently sorted into a single sorted array without using extra space. This makes a merge sort rather well suited for lists, which merge easily, but is immutable so the idea of in-place operations does not make sense. Writing a merge sort that works with arrays and does not consume more than O(n) memory is a bit trickier.

We begin with the simplest form of merge sort. This is a sort of a `List` that uses a recursive merge. The code for that function is shown here.

4. Or within one of being equal in the case of odd numbers of elements.
