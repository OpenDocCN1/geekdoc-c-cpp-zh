
Given a flagged bubble sort an array that is already sorted, it will only run through it once, doing n - 1 comparisons. We would call that O(n). Granted, that is a BEST-CASE scenario. The best-case is rarely of interest. Instead, we typically worry about AVERAGE-CASE and WORST-CASE situations.3

So what are the average and worst-case behaviors of insertion sort? The outer loop clearly happens n - 1 times. So we can do a summation much like what we did above. However, the inner loop happens a variable number of times. In the worst-case, which would be getting the data in reverse order, the inner loop will run i times and we get exactly the same behavior as with the bubble and selection sorts. In the best-case, which is data in the proper order, the inner loop does only one check. This gives linear performance, O(n), because

\( C = \sum_{i=1}^{n-1} 1 = n - 1. \)

On average we expect something halfway between these extremes, we expect the inner loop to do i / 2 comparisons. This gives

\( C = \sum_{i=1}^{n-1} \frac{i}{2} = \frac{n(n-1)}{4} = \frac{1}{4}n^2 - \frac{1}{4}n. \)

While this is better than the behavior of the other sorts by a factor of two, it is still O(n^2). This is because doubling the size of the input still makes it take four times longer and that is what we generally care about the most.

So how good or bad is O(n^2)? Functions like this that grow as a polynomial function are referred to in a very general way as being tractable, because you can use them for fairly large values of n and still expect the calculation to finish in a reasonable time. We will see later on that not all algorithms have this behavior. However, O(n^2) is not great if the value of n gets extremely large. We have no problem using these sorts for arrays with 100 or 1000 values. However, as you continue to add zeros, these methods will prove to be too slow. Each factor of 10 in the size causes the program to do 100 times as many comparisons and generally this leads to it taking 100 times longer to complete. As such, these methods become unusable if n gets big enough. Fortunately, there are alternatives.

### 13.1.7 Shell Sort (Diminishing Gap Sort)

The first alternative sort we will look at is the SHELL SORT, also called the diminishing gap sort. This sort was first proposed in 1959 by Donald Shell and it was one of the first general sort algorithms developed that is faster than O(n^2), though some minor changes had to be made in order to get that performance for the worst case. The basic idea of this sort is one that might seem a bit counterintuitive. It performs an insertion sort repeatedly on different subsets of the full array. To start with, the subsets are taken to be groups of elements that are widely spaced. The spacing between the elements in each subset is called the “gap”. As the alternate name implies, the gap is then decreased in size for each run through the sort.

The counterintuitive aspect of this sort is that performing insertion sorts multiple times should sort the array faster than doing it outright. This can work because a sort with a smaller gap size maintains the ordering at the larger gap size so work is not undone, and the insertion sort is very efficient on partially ordered data. The sorts with large gaps do very little work compared to the smaller gaps because they do not contain many elements, but once you get to the smaller gaps the data is mostly sorted so you get close to the best-case performance of the insertion sort. The sort always ends with a gap size of 1, which is doing a normal insertion sort, so you know that the result is fully sorted.

The only trick to the Shell sort is figuring out what to do about the gap. The initial suggestion was to start at half the size of the Array and decrease it by factors of 2. This often works well, but spacings that are factors of 2 apart will keep even and odd subsets separate until you get down to a gap of 1 and in certain cases that can actually lead to O(n^2) behavior. For this reason, we use a slightly different factor.

```
def shellSort(a:Array[Double]) {
  var gap=a.length/2
  while(gap>=1) {
    for(i = gap until a.length) {
      var j=gap
      val tmp=a(j)
      while(i>=0 && a(i)>tmp) {
        a(i+gap) = a(i)
        i -= gap
      }
      renderSort(a)
    }
    a(i+gap) = tmp
    renderSort(a)
  }
  gap=(gap/2.2).round.toInt
}
```

This code was created by defining the var gap and writing the while loop, then cutting and pasting the insertion sort inside of the while loop. Once there, all the places where i was incremented or decremented by 1 were changed so the 1 was a gap. The factor of 2.2 gives better spacings though you do need to round and convert back to an Int. Two calls to renderSort were left in this code so that you can easily visualize it. Of the sorts we have discussed so far, this one is probably the most important to visualize to get a grasp on what it is doing and why the process of reducing the gap is significant.

The exact order of the Shell sort is harder to pin down. This is largely because it varies with the selection of gap scaling and can range from O(n^2) at the poor end all the way to O(n log^2 n) at the good end. Reasonable implementations like the one shown here will tend to give O(n^(3/2)) performance. This might not seem like a tremendous improvement, but if n gets large, the difference can be quite dramatic.

## 13.2 Searching

While sorting data is something that we do a fair bit with computers, searching for data is a far more common task. A lot of the things that you do with computers on a regular basis involve searching for information either just to retrieve it or to modify information related to what is found. This makes sense, as running through data is something that computers do particularly quickly and efficiently.

### 13.2.1 Sequential Search (Linear Search)

The most basic form of search is the SEQUENTIAL or LINEAR SEARCH. This involves running through data one element at a time and checking each one to see if it matches what you are looking for. If it finds what you are looking for, it either returns the data or an index where it can be found. If it gets to the end without finding it, it will return something to indicate that the data was not there. The following code is a linear search through an Array of Ints.

```
def linearSearch(a:Array[Int],value:Int):Int = {
  var i=0
  while(i < a.length && a(i)!=value) {
    i+=1
  }
  if(i > a.length) -1 else i
}
```

This search returns the index of the first element in the Array whose value is the same as what was passed in. It does this with a while loop so that it can stop early if it is found. The if statement is needed because the common idiom when returning an index is to return -1 when the value is not found. We can get rid of this conditional at the end if we count backwards.

```
def linearSearchForLast(a:Array[Int],value:Int):Int = {
  var i=a.length-1
  while(i >= 0 && a(i)!=value) {
    i-=1
  }
  i
}
```

This modified version of the code starts at the end and goes backwards. It is a bit simpler, but it fundamentally alters the description of the function as we now find the last occurrence instead of the first.

There are quite a few different methods on the Scala collections that do searching. For the collections that we have learned about, these are all performing linear searches. They include the following, roughly as they are defined in Seq[A]:4

- def find(p: (A) => Boolean): Option[A]
- def indexOf(elem: A, from: Int): Int
- def indexOf(elem: A): Int
- def indexOfSlice(that: Seq[A], from: Int): Int
- def indexOfSlice(that: Seq[A]): Int
- def indexWhere(p: (A) => Boolean, from: Int): Int
- def indexWhere(p: (A) => Boolean): Int
- def lastIndexOf(elem: A, end: Int): Int
- def lastIndexOf(elem: A): Int
- def lastIndexOf(p: (A) => Boolean, end: Int): Int
- def lastIndexWhere(p: (A) => Boolean): Int

Many of these methods come in pairs where one of the two takes an extra Int argument for an index in the collection that it should start working from. Only the first method returns an element from the collection, all the others return indices. The one that does return an element wraps it in an Option so that if no match is found it can return None. If no match is found for the methods that return an index, they will return -1.

### 13.2.2 Binary Search

Even though computers are very fast, linear search is far from ideal, mainly because searching is something that is done so very frequently. If the data is not ordered in any way, linear search is your only option. To understand this, imagine you are handed a normal phone book and asked to find the person who has a given phone number. Due to the fact that phone books are not ordered by phone numbers, your only recourse is to go through each and every line and check the numbers against what you are looking for. In any reasonably sized city this is something that no human would actually undertake.

If this were the only way to look through a telephone book people would not bother to keep them.5 However, people do keep telephone books because they rarely look things up by number. Instead, people normally look things up by name and the telephone book is sorted by name. This ordering of the elements can lead to much more efficient searches. You might not be able to write a good algorithm for how you really look things up in a telephone book, but we can consider your first step and use that as a direction for writing an efficient algorithm.

Given a large phone book and a name, you will open it up and look at what is on the page you open to. Odds are good that you will not get exactly the right page. However, comparing what you are looking for to what is on the page gives you a significant piece of information. If what you are looking for comes earlier in the alphabet than what is on the page you will only look at other pages before that one. You basically throw everything after that page out of your search without even looking at it. Similarly, if what you are looking for comes after the page you have opened to you will only consider pages after the current one. You will generally repeat this process in a manner that is not easy to describe in an algorithm just because your method of picking pages might be impacted by things like the binding of the book and whether one page sticks out a bit further than another.

The idea of looking at a location and only considering things before or after it based on a sorted order can be used to create fast searching algorithms. The most general of which is the BINARY SEARCH. In a binary search, you keep track of a range of elements that you are considering by two integer indexes. We will call them start and end. At any given time, you know that the value you are looking for, if it is present, will be at an index in the range i ∈ [start, end].6 So if we are searching the whole Array, then initially start is 0 and end is the length of the Array. We consider the midpoint of the range, mid = (start + end) / 2, and check if the element at mid. If it is, we return mid. Otherwise we check if what we are looking for is greater or less than the element at mid and cut down our range accordingly.

To begin with, we will present an imperative version of this algorithm that uses a while loop and several var declarations.

5 Thanks to rapidly changing technology and remarkable changes in computer speed and usability, it is not clear people are bothering to keep phone books anyway.

6 As a reminder, this notation implies that the range is inclusive for start and exclusive for end.
