```
11
12 // insert elements to queue
13 queue.offer( 3.2 );
14 queue.offer( 9.8 );
15 queue.offer( 5.4 );
16
17 System.out.print( "Polling from queue: " );
18
19 // display elements in queue
20 while ( queue.size() > 0 )
21 {
22 System.out.printf( "%.1f ", queue.peek() ); // view top element
23 queue.poll(); // remove top element
24 } // end while
25 } // end main
26 } // end class PriorityQueueTest

Polling from queue: 3.2 5.4 9.8
```

Fig. 20.15 | PriorityQueue test program. (Part 2 of 2)

Line 10 creates a PriorityQueue that stores Doubles with an initial capacity of 11 elements and orders the elements according to the object’s natural ordering (the defaults for a PriorityQueue). PriorityQueue is a generic class. Line 10 instantiates a PriorityQueue with type argument Double. Class PriorityQueue provides five additional constructors. One of these takes an int and a Comparator object to create a PriorityQueue with the initial capacity specified by the int and the ordering by the Comparator. Lines 13–15 use method offer to add elements to the priority queue. Method offer throws a NullPointerException if the program attempts to add a null object to the queue. The loop in lines 20–24 uses method size to determine whether the priority queue is empty (line 20). While there are more elements, line 22 uses PriorityQueue method peek to retrieve the highest-priority element in the queue for output (without actually removing it from the queue). Line 23 removes the highest-priority element in the queue with method poll, which returns the removed element.

# 20.10 Sets

A Set is an unordered Collection of unique elements (i.e., no duplicate elements). The collections framework contains several Set implementations, including HashSet and TreeSet. HashSet stores its elements in a hash table, and TreeSet stores its elements in a tree. Hash tables are presented in Section 20.11. Trees are discussed in Section 22.7.

Figure 20.16 uses a HashSet to remove duplicate strings from a List. Recall that both List and Collection are generic types, so line 16 creates a List that contains String objects, and line 20 passes a Collection of Strings to method printNonDuplicates. Method printNonDuplicates (lines 24–35) takes a Collection argument. Line 27 constructs a HashSet<String> from the Collection<String> argument. By definition, Sets do not contain duplicates, so when the HashSet is constructed, it removes any duplicates in the Collection. Lines 31–32 output elements in the Set.