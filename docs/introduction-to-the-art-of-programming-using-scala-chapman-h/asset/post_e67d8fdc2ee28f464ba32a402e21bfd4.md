
![](img/ac77fa5629f6b6775571d77945ea990e_835_0.png)

FIGURE 32.5: This shows a pictorial representation of the alternate data structure that can be used as an efficient priority queue for collision handling. The top array keeps the heads of lists for different time brackets during the time step. The left array is the heads of lists for different particles. All lists are doubly linked so that nodes can be removed without finding the one before it.

with a heap. For the general case, that is the ideal structure. Not all problems fit the general case though. In this situation, a heap is probably worse than a sorted linked list and the only way you can get significantly better performance is if you write your own data structure.

## 32.3 Heapsort

Any priority queue implementation can be turned into a sort. Simply add all the elements to the queue and remove them. They will come off in sorted order. Insertion sort is roughly what you get if you do this with a sorted array or linked list. The priority queue described in the above aside gives something like a bucket sort. If you build a sort from a heap-based priority queue, you get the heapsort. The fact that the ideal heap uses an array means that heapsort can be done completely in place. Simply build the heap on one side of the array and extract to the other.

Here is an implementation of a heapsort. This builds the heap using value as priority so higher values will dequeue earlier. They are then dequeued to fill in the array starting with the end.

```
def heapsort[A](a:Array[A])(comp: (A,A)=>Int) {
for(end <- 1 until a.length) {
val tmp = a(end)
var bubble = end
while(bubble>0 && comp(tmp,a((bubble+1)/2-1))>0) {
a(bubble) = a((bubble+1)/2-1)
bubble = (bubble+1)/2-1
}
a(bubble) = tmp
}
for(end <- a.length-1 until 0 by -1) {
val tmp = a(end)
a(end) = a(0)
var stone = 0
var flag = true
while(flag && (stone+1)*2-1 < end) {
val greaterChild = if((stone+1)*2<end &&
comp(a((stone+1)*2-1),a((stone+1)*2))>0)
(stone+1)*2 else (stone+1)*2-1
if(comp(a(greaterChild),tmp)>0) {
a(stone) = a(greaterChild)
stone = greaterChild
} else {
flag = false
}
}
a(stone) = tmp
}
}
```

You should notice similarities between parts of this code and the heap implementation. The first for loop contains code that looks like enqueue. The second loop contains code that looks like dequeue. Some modifications had to be made because the array that is passed in does not include a blank element at the front.

This sort is O(n log(n)), the same as for merge sort and quicksort. Unlike those two, the heapsort is not recursive. It is also stable, like the mergesort, and can be done in place, like the quicksort. These factors make it a nice sort for a number of different applications.

## 32.4 End of Chapter Material

### 32.4.1 Summary of Concepts

- Binary heaps are one type of data structure that allow quick retrieval of a maximum priority element.
- They are based on a binary tree structure.
- They are always complete and have heap-ordering.
- Numbering tree elements beginning with one going in breadth-first order gives a simple mathematical relationship between indices of parents and children.
- This leads to the most efficient implementation using an array because the heap is always complete.

- Binary heaps can be used to implement efficient priority queues. Both `enqueue` and `dequeue` are always O(log(n)) because the heap is a complete tree.
- The heap can be used as the basis for a sort called the heapsort.

### 32.4.2 Exercises

- 1. Perform a speed test to compare the speed of the sorted list-based priority queue from chapter 26 using a sorted list to the heap version presented in this chapter. Use exponentially spaced numbers of elements to get a broad range of n values.
- 2. Implement a binary heap that does not leave the 0 element empty. Test and debug it to make sure it works.
- 3. If you did the exercise above, you can now do a speed comparison of the heap code in the text to that which starts the heap elements at the zero index.
- 4. The last aside in the chapter describes an alternate implementation for a priority queue that works well for the collision simulation where scheduled events have to be removed regularly. Write code for this and compare its speed to other priority queue implementations that you have.

### 32.4.3 Projects

For this chapter, you should convert whatever you did in chapter 26 from the implementation you used in that chapter to one of the ones presented in this chapter. For the simulation workbench, if you have done a collisional simulation, consider doing the special priority queue that makes it easy to remove events.

## Chapter 33

## Direct Access Binary Files

- 33.1 Random Access Files ........................ 805
- 33.1.1 Fixed Record Length ...................... 806
- 33.1.2 Indexed Variable Record Length ........... 811
- 33.2 Linked Structures in Files ................. 813
- 33.3 End of Chapter Material .................... 821
- 33.3.1 Summary of Concepts ...................... 821
- 33.3.2 Exercises ................................ 821
- 33.3.3 Projects ................................. 822

Back in chapter 9 we learned about basic text files. These had the advantage of being simple. They were reasonably easy to program and the files themselves could be edited with a standard text editor. Unfortunately, they did not have any inherent meaning and they were very brittle to edit. Small mistakes could easily invalidate the whole file. These problems were corrected by using XML starting with chapter 14. Both flat text and XML have the downfall that they are slow and bloated in size. In these areas, XML is worse than flat text. To fix those problems we need to move in the opposite direction and go to binary files. Unfortunately, this move takes away the advantage that text and XML have that they can be read and edited easily with text editors. We saw how we could read and write in native binary in chapter 22 with the DataInputStream and DataOutputStream as well as how whole objects could be serialized to binary using ObjectInputStream and ObjectOutputStream.

In this chapter, we are going to take another step with binary files to make it so that they can be used like large arrays with the ability to access and read values at random locations. This makes many more things possible with files and is an essential part of applications that need to deal with extremely large data sets.

## 33.1 Random Access Files

Back in chapter 22 we focused on streams. The term stream matches their nature. Like water flowing by, data from a stream can be read as it goes by, but once it has gone by you can not bring it back. You also can not choose to just be at whatever position you want. For this capability we turn to a different class in the java.io package, RandomAccessFile. Looking at this class in the API will show you that it includes all the read methods from DataInputStream and the write methods from DataOutputStream. It is immediately clear that this one class gives you the ability to do both input and output in binary format. The real power of this class comes from the seek(pos:Long) method, which can jump to any location in a file. The partner of seek is getFilePointer():Long, which returns the

| Type | Size in Bytes |
| :--- | :--- |
| Byte | 1 |
| Short | 2 |
| Int | 4 |
| Long | 8 |
| Float | 4 |
| Double | 8 |
| Boolean | 1 |
| Char | 2 |

TABLE 33.1: This table shows how many bytes are written to disk for each of the basic value types using either DataOutputStream or RandomAccessFile.

current location in the file. Putting this all together means that you can jump around in a file and read or write data in any way that you want.

To create a new `RandomAccessFile`, you pass arguments of the file to open, either as a `java.io.File` or a `String`, and a `mode:String`. The `mode` specifies how that file is going to be accessed. It is only allowed to have one of the following values.

- "r" - Open the file for reading only. If this is used and any of the write methods are invoked, an `IOException` will be thrown.
- "rw" - Open the file for reading and writing. This mode will try to create a file if it does not exist.
- "rws" - Open the file for reading and writing with the additional requirement that calls that modify the file in any way synchronously go to the storage device. This will slow things down as it makes buffering of disk activity impossible, but is important for critical applications that need the file to be in a consistent configuration regardless of what happens to the application.
- "rwd" - Much like "rws", but only requires synchronization when the contents of the file are altered.1

If you use any other value for the `mode` an exception will be thrown. We will typically use "rw" as the mode so it will look like this.

```
val raf = new RandomAccessFile("binaryFile.bin", "rw")
```

### 33.1.1 Fixed Record Length

The simplest usage of a binary file is with fixed length records. This is where you store data in blocks of the same size. This is fairly easy when your data is composed of a fixed number of fixed size elements like `Int` and `Double`. In that situation you simply add up the sizes of all the elements. Table 33.1 shows the sizes of the basic types in Scala in bytes written to a file. So if the record to be written was a point in 3-D space that has an integer value associated with it, you would write out three `Double`s and one `Int` using a total of 3 * 8 + 4 = 28 bytes.

Many types of data will make the process of determining a length a bit more complex.

1 Files also have metadata associated with them. The "rws" mode will force synchronization when either metadata or contents are changed.
