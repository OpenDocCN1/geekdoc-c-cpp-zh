```
def insertionSort(start:Int,end:Int) {
for(i <- start+1 until end) {
val tmp = a(i)
var j = i - 1
while(j>=0 && comp(a(j),tmp)>0) {
a(j+1) = a(j)
j -= 1
}
a(j+1) = tmp
}
}
```

```
def pickPivot(start:Int,end:Int) = {
val mid = start + (end-start)/2
val sm = comp(a(start),a(mid))
val se = comp(a(start),a(end-1))
if(sm<0 && se>=0 || sm>=0 && se<0) start
else {
val me = comp(a(mid),a(end-1))
if(sm<=0 && me<0 || sm>=0 && me>=0) mid else end-1
}
}
```

```
def qsRecur(start:Int,end:Int) {
if(start<end-1) {
val pivot = pickPivot(start,end)
var p = a(pivot)
a(pivot) = a(start)
a(start) = p
var (low,high) = (start+1,end-1)
while(low<high) {
if(comp(a(low),p)<0) {
low += 1
} else {
val tmp = a(low)
a(low) = a(high)
a(high) = tmp
high -= 1
}
}
a(start) = a(high)
a(high) = p
qsRecur(start,high)
qsRecur(low,end)
} else {
insertionSort(start,end)
}
}
qsRecur(0,a.length)
```

The pivot selection works by finding the median of the first, middle, and last elements in the range. While technically this only eliminates selecting the smallest or largest element, it improves the probability of picking an element near the middle dramatically. It also provides ideal performance for arrays that were already sorted.