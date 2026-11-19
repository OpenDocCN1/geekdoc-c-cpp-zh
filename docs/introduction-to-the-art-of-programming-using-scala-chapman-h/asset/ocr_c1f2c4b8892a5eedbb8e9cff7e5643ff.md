the down arrows are not associated with much work. It is the up arrows where the work is done.

# 15.6.1.2 Quicksort

Another divide and conquer sort is QUICKSORT. The idea of quicksort is to pick a special element called the pivot, then move it to the correct location with all the elements that are less than before it and all those that are greater than after it. Those elements to either side will not yet be sorted so recursive calls are made to sort each of them. The recursion terminates when it gets down to a single element.

Unlike merge sort, quicksort can be done in-place. However, that will be left as an exercise for chapter 28. For now we will make the quicksort like our merge sort and work on a List, for which the idea of being done in-place does not make sense.

The quality of a quicksort is largely dependent on the selection of a pivot. A good pivot will be in the middle of the collection to cut it in half. A really bad pivot would be the minimum or maximum element which does nothing to split up the data and only pulls out that one element from the next level of the recursion. Keeping with the idea of simplicity for the implementations in this chapter, we will use the first element as the pivot. This is not a good way to do this in general and can lead to very bad behavior on sequences that are already sorted. That too will be addressed in chapter 28.

With these simplifications in place, we can write a version of quicksort with the following code.

```
def quicksort(lst:List[Double]):List[Double] = lst match {
  case Nil =>> lst
  case h ::Nil =>> lst
  case _ =>
    val pivot = lst.head
    val (less, greater) = lst.tail.partition(_<pivot)
    quicksort(less) ::: (pivot ::: quicksort(greater))
}
```

The pivot is set to the head of the List. We then use partition to split the rest of the elements between those that are less than the pivot and those that are not. Finally, we call quicksort on those two sublists and put the whole thing together into a result. The result is a short and simple sort function that actually works fairly well on random data.

It is worth asking what the order of this sort really is. Unlike the merge sort, which is very stable in the amount of work that it does, the performance of our quicksort can vary dramatically depending on the input. Like the merge sort, each level of the recursion does O(n) work. In this case that work is the partition and sticking Lists together. If the pivot is in the middle of the values, each level of the data is cut in half and we get O(log(n)) levels for the recursion and O(n log(n)) overall performance. For random data, this is the expected behavior. However, our simple pivot selection can lead to very poor behavior and this sort is O(n^2) if the input is already sorted.

The last thing to note about quicksort is that unlike merge sort, it does most of its work going down the call stack. The call to partition is where all the comparisons happen. This List version does have to merge Lists on the way back up the call stack. The version we write with Arrays in chapter 28 will not have to do even that.