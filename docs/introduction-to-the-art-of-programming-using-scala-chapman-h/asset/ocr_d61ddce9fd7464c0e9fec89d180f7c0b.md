```
```scala
if(root==null) {
    root = new Node(kv._1,kv._2)
} else {
    var rover = root
    var parent:Node = null
    var c = comp(kv._1,rover.key)
    while(c!=0 && rover!=null) {
        parent = rover
        rover = if(c<0) rover.left else rover.right
        if(rover!=null) c = comp(kv._1,rover.key)
    }
    if(c==0) {
        rover.key = kv._1
        rover.data = kv._2
    } else if(c<0) {
        parent.left = New Node(kv._1,kv._2)
    } else {
        parent.right = New Node(kv._1,kv._2)
    }
}
this
}
```
```

```
```scala
def ==(key:K) = {
    def findVictim(n:Node):Node = {
        if(n==null) null
        else {
            val c = comp(key,n.key)
            if(c==0) {
                if(n.left==null) n.right
                else if(n.right==null) n.left
                else {
                    val (key,data,node) = deleteMaxChild(n.left)
                    n.left = node
                    n.key = key
                    n.data = data
                    n
                }
            } else if(c<0) {
                n.left = findVictim(n.left)
            } else {
                n.right = findVictim(n.right)
            }
            n
        }
    }
}
```
```

```
```scala
def deleteMaxChild(n:Node):(K,V,Node) = {
    if(n.right==null) {
        (n.key,n.data,n.left)
    } else {
        val (key,data,node) = deleteMaxChild(n.right)
        n.right = node
        (key,data,n)
    }
}
```
```