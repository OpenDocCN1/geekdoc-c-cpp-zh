
## DISPLAY 18.19 Some Modifying Generic Functions

```
1 template<class T>
2 void swap(T& variable1, T& variable2);
3 //Interchanges the values of variable1 and variable2
   The name of the iterator type parameter tells the kind of iterator for which the function works.
   Remember that these are minimum iterator requirements. For example, ForwardIterator
   works for forward iterators, bidirectional iterators, and random access iterators.
4 template<class ForwardIterator1, class ForwardIterator2>
5   ForwardIterator2 copy(ForwardIterator1 first1, ForwardIterator1 last1,
6                         ForwardIterator2 first2);
7 //Precondition: The ranges [first1, last1) and [first2, last2) are the same size.
8 //Action: Copies the elements at locations [first1, last1) to locations
9 //   [first2, last2).
10 //Returns last2.
11 //Time complexity: linear in the size of the range [first1, last1).
12 template<class ForwardIterator, class T>
13   ForwardIterator remove(ForwardIterator first, ForwardIterator last,
14                          const T& target);
15 //Removes those elements equal to target from the range [first, last).
16 //The size of
17 //the container is not changed. The removed values equal to target are
18 //moved to the
19 //end of the range [first, last). There is then an iterator i in this
20 //range such that
21 //all the values not equal to target are in [first, i). This i is returned.
22 //Time complexity: linear in the size of the range [first, last).
23 template<class BidirectionalIterator>
24   void reverse(BidirectionalIterator first, BidirectionalIterator last);
25 //Reverses the order of the elements in the range [first, last).
26 //Time complexity: linear in the size of the range [first, last).
27 template<class RandomAccessIterator>
28   void random_shuffle(RandomAccessIterator first, RandomAccessIterator last);
29 //Uses a pseudorandom number generator to randomly reorder the elements
30 //in the range [first, last).
31 //Time complexity: linear in the size of the range [first, last).
```

## SELF-TEST EXERCISES

- 21. Can you use the random_shuffle template function with a list container?
- 22. Can you use the copy template function with vector containers, even though copy requires forward iterators and vector has random access iterators?

## Set Algorithms

Display 18.20 shows a sample of the generic set operation functions defined in the STL. Note that these generic algorithms assume the containers store their elements in sorted order. The containers set, map, multiset, and multimap do store their elements in sorted order, so all the functions in Display 18.20 apply to these four template class containers. Other containers, such as vector, do not store their elements in sorted order and these functions should not be used with such containers. The reason for requiring that the elements be sorted is so that the algorithms can be more efficient.

## DISPLAY 18.20 Set Operations (part 1 of 2)

> These operations work for sets, maps, multisets, multimaps (and other containers) but do not work for all containers. For example, they do not work for vectors, lists, or deques unless their contents are sorted. For these containers to work, the elements in the container must be stored in sorted order. These operators all work for forward iterators, which means they also work for bidirectional and random access iterators. (In some cases they even work for other kinds of iterators, which we have not covered in any detail.)

```
1 template<class ForwardIterator1, class ForwardIterator2>
2 bool includes(ForwardIterator1 first1, ForwardIterator1 last1,
3 ForwardIterator2 first2, ForwardIterator2 last2);
4 //Returns true if every element in the range [first2, last2) also occurs in the
5 //range [first1, last1). Otherwise, returns false.
6 //Time complexity: Linear in the size of [first1, last1) plus [first2, last2).
7
8 template<class ForwardIterator1, class ForwardIterator2,
9 class ForwardIterator3>
10 void set_union(ForwardIterator1 first1, ForwardIterator1 last1,
11 ForwardIterator2 first2, ForwardIterator2 last2,
12 ForwardIterator3 result);
13 //Creates a sorted union of the two ranges [first1, last1) and [first2, last2).
14 //The union is stored starting at result.
15 //Time complexity: Linear in the size of [first1, last1) plus [first2, last2).
16
17 template<class ForwardIterator1, class ForwardIterator2,
18 class ForwardIterator3>
19 void set_intersection(ForwardIterator1 first1, ForwardIterator1 last1,
20 ForwardIterator2 first2, ForwardIterator2 last2,
21 ForwardIterator3 result);
22 //Creates a sorted intersection of the two ranges [first1, last1) and
23 [first2, last2).
24 //The intersection is stored starting at result.
25 //Time complexity: Linear in the size of [first1, last1) plus [first2, last2).
26
27 template<class ForwardIterator1, class ForwardIterator2,
28 class ForwardIterator3>
```

## DISPLAY 18.20 Set Operations (part 2 of 2)

```
28 void set_difference(ForwardIterator1 first1, ForwardIterator1 last1,
29 ForwardIterator2 first2, ForwardIterator2 last2,
30 ForwardIterator3 result);
31 //Creates a sorted set difference of the two ranges [first1, last1) and
32 //[first2, last2).
33 //The difference consists of the elements in the first range that are not in the
34 //second.
35 //The result is stored starting at result.
36 //Time complexity: Linear in the size of [first1, last1) plus [first2, last2).
```

## SELF-TEST EXERCISE

- 23. The mathematics course version of a set does not keep its elements in sorted order and it has a union operator. Why does the set_union template function require that the containers keep their elements in sorted order?

## Sorting Algorithms

Display 18.21 gives the declarations and documentation for two template functions, one to sort a range of elements and one to merge two sorted ranges of elements. Note that the sorting function sort guarantees a run time of O(N log N). Although it is beyond the scope of this book, it can be shown that you cannot write a comparison-based sorting algorithm that is faster than O(N log N). So this guarantees that the sorting algorithm is as fast as is possible, up to a constant multiple.

## DISPLAY 18.21 Some Generic Sorting Algorithms

```
1 template<class RandomAccessIterator>
2 void sort(RandomAccessIterator first, RandomAccessIterator last);
3 //Sorts the elements in the range [first, last) into ascending order.
4 //Time complexity: O(N log N), where N is the size of the range [first, last).
5
6 template<class ForwardIterator1, class ForwardIterator2, class ForwardIterator3>
7 void merge(ForwardIterator1 first1, ForwardIterator1 last1,
8 ForwardIterator2 first2, ForwardIterator2 last2,
9 ForwardIterator3 result);
10 //Precondition: The ranges [first1, last1) and [first2, last2) are sorted.
11 //Action: Merges the two ranges into a sorted range [result, last3), where
12 //last3 = result + (last1 - first1) + (last2 - first2).
13 //Time complexity: linear in the size of the range [first1, last1)
14 //plus the size of [first2, last2).
```

> Sorting uses the < operator, and so the < operator must be defined. There are other versions, not given here, that allow you to provide the ordering relation. Sorted means sorted into ascending order.

## CHAPTER SUMMARY

- An iterator is a generalization of a pointer. Iterators are used to move through the elements in some range of a container. The operations ++, --, and dereferencing * are usually defined for an iterator.

- Container classes with iterators have member functions end() and begin() that return iterator values such that you can process all the data in the container as follows:

```
for (p = c.begin(); p != c.end(); p++)
process *p /* p is the current data item. */
```

- The main kinds of iterators are
  - Forward iterators: ++ works on the iterator.
  - Bidirectional iterators: both ++ and -- work on the iterator.
  - Random access iterators: ++, --, and random access all work with the iterator.

- With a constant iterator p, the dereferencing operator *p produces a read-only version of the element. With a mutable iterator p, *p can be assigned a value.

- A bidirectional container has reverse iterators that allow your code to cycle through the elements in the container in reverse order.

- The main container template classes in the STL are list, which has mutable bidirectional iterators, and the template classes vector and deque, both of which have mutable random access iterators.

- stack and queue are container adaptor classes, which means they are built on top of other container classes. A stack is a last-in/first-out container. A queue is a first-in/first-out container.

- The set, map, multiset, and multimap container template classes store their elements in sorted order for efficiency of search algorithms. A set is a simple collection of elements. A map allows storing and retrieving by key values. The multiset class allows repetitions of entries. The multimap class allows a single key to be associated with multiple data items.

- The STL includes template functions to implement generic algorithms with guarantees on their maximum running time.

## Answers to Self-Test Exercises

- 1. v.begin() returns an iterator located at the first element of v. v.end() returns a value that serves as a sentinel value at the end of all the elements of v.

- 2. *p is the dereferencing operator applied to p. *p is a reference to the element at location p.
