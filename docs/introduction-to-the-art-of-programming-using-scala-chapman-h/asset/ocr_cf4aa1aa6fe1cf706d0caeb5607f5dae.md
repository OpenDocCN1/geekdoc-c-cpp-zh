```
class BinaryHeapPriorityQueue[A : Manifest](comp: (A,A)=>Int) extends
PriorityQueue[A] {
private var heap = new Array[A](10)
private var end = 1

def enqueue(obj:A) {
if(end>=heap.length) {
val tmp = new Array[A](heap.length*2)
Array.copy(heap,0,tmp,0,heap.length)
heap = tmp
}
var bubble = end
while(bubble>1 && comp(obj,heap(bubble/2))>0) {
heap(bubble) = heap(bubble/2)
bubble /= 2
}
heap(bubble) = obj
end += 1
}

def dequeue():A = {
val ret = heap(1)
end -= 1
val temp = heap(end)
heap(end) = heap(0) // Clear reference to temp
var stone = 1
var flag = true
while(flag && stone*2<end) {
var greaterChild = if(stone*2+1<end && comp(heap(stone*2+1),heap(stone*2))>0)
stone*2+1 else stone*2
if(comp(heap(greaterChild),temp)>0) {
heap(stone) = heap(greaterChild)
stone = greaterChild
} else {
flag = false
}
}
heap(stone) = temp
ret
}

def peek:A = heap(1)
def isEmpty:Boolean = end==1
}
```

The enqueue method begins with a check to see if there is space in the array for a new element. If not, a bigger array is created. As with other similar pieces of code written in this book, the size of the array is doubled so that the amortized cost of copies will be O(1). The rest of the enqueue method makes an Int called bubble that will walk up the heap to find where the new element should go. It is initialized to end, the first unused location in the array. The main work is done in a while loop that goes as long as the bubble is greater than an index of 1 or the parent of bubble, located at index bubble/2, has a higher-priority than the new element. When the loop terminates, the new element is placed at the location of the bubble and end is incremented.