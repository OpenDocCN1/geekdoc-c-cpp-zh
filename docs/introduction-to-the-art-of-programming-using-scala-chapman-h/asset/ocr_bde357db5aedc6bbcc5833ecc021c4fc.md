```
object DrawBouncingBalls {
def apply(p:DrawTransform,data:xml.Node) = {
new DrawBouncingBalls(p,Vector((data"ball").map(bxml => {
val x=(bxml"@x").text.toDouble
val y=(bxml"@y").text.toDouble
val vx=(bxml"@vx").text.toDouble
val vy=(bxml"@vy").text.toDouble
val size=(bxml"@size").text.toDouble
Ball(x,y,vx,vy,size,0.0)
}):_*)
})
}
def apply(p:DrawTransform,minSize:Double = 0.01,maxSize:Double = 0.05) = {
new DrawBouncingBalls(p,Vector.fill(20) {
val size = minSize+math.random*(maxSize-minSize)
Ball(size*math.random*(1-2*size),size*math.random*(1-2*size),
(math.random-0.5)*0.02,(math.random-0.5)*0.02,size,0.0)
})
}
}
```

```
case class Ball(x:Double,y:Double,vx:Double,vy:Double,size:Double,time:Double) {
def toXML = <ball x={x.toString} y={y.toString}
vx={vx.toString} vy={vy.toString} size={size.toString}/>
def advanceTo(t:Double) = {
val dt = t-time
copy(x = x+vx*dt, y = y+vy*dt, time = t)
}
}
```

```
private val wallInfoSeq = Seq[Ball => Double, (Double,Double,Double,Double) =>
(Double,Double)](
(b => if(b.vx<0) b.time-(b.x-b.size)/b.vx else -1, (x,y,vx,vy) =>
(vx.abs,vy)),
(b => if(b.vx>0) b.time+(1-b.x-b.size)/b.vx else -1, (x,y,vx,vy) =>
(vx.abs,vy)),
(b => if(b.vy<0) b.time-(b.y-b.size)/b.vy else -1, (x,y,vx,vy) =>
(vx,vy.abs)),
(b => if(b.vy>0) b.time+(1-b.y-b.size)/b.vy else -1, (x,y,vx,vy) =>
(vx,-vy.abs)))
}
```

The most significant changes are reflected at the top with two new class-level variables and modifications to the code in the timer. The new class-level variables are an array to mirror the vector while the processing is happening and a priority queue that holds a type called Coll1Event, which is a trait declared later in the code.

The timer code checks to see if either of those is null and creates them if so. This has to be done for the purposes of serialization. The main changes to the logic occur in the action for the timer. The workCopy variable is initialized to have a copy of the balls with gravity applied. Then for each ball, all events that happen during the next time unit are found relative to all the balls after it in the array. The condition of only checking against particles later in the list prevents us from double finding collisions. Then as long as the priority queue