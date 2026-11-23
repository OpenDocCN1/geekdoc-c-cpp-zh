# DISPLAY 18.18 Some Nonmodifying Generic Functions

These all work for forward iterators, which means they also work for bidirectional and random access iterators. (In some cases they even work for other kinds of iterators, which we have not covered in detail.)

```
1 template<class ForwardIterator, class T>
2 ForwardIterator find(ForwardIterator first,
3                     ForwardIterator last, const T& target);
4 //Traverses the range [first, last) and returns an iterator located at
5 //the first occurrence of target. Returns second if target is not found.
6 //Time complexity: linear in the size of the range [first, last).
7 
8 template<class ForwardIterator, class T>
9 int count(ForwardIterator first, ForwardIterator last, const T& target);
10 //Traverses the range [first, last) and returns the number
11 //of elements equal to target.
12 //Time complexity: linear in the size of the range [first, last).
13 
14 template<class ForwardIterator1, class ForwardIterator2>
15 bool equal(ForwardIterator1 first1, ForwardIterator1 last1,
16           ForwardIterator2 first2);
17 //Returns true if [first1, last1) contains the same elements in the same order as
18 //the first last1-first1 elements starting at first2. Otherwise, returns false.
19 //Time complexity: linear in the size of the range [first, last).
20 
21 template<class ForwardIterator1, class ForwardIterator2>
22 ForwardIterator1 search(ForwardIterator1 first1, ForwardIterator1 last1,
23                         ForwardIterator2 first2, ForwardIterator2 last2);
24 //Checks to see if [first1, last2) is a subrange of [first1, last1).
25 //If so, it returns an iterator located in [first1, last1) at the start of
26 //the first match. Returns last1 if a match is not found.
27 //Time complexity: quadratic in the size of the range [first1, last1).
28 
29 template<class ForwardIterator, class T>
30 bool binary_search(ForwardIterator first, ForwardIterator last,
31                   const T& target);
32 //Precondition: The range [first, last) is sorted into ascending order using <.
33 //Uses the binary search algorithm to determine if target is in the range
34 //[first, last).
35 //Time complexity: For random access iterators O(log N). For non-random-access
36 //iterators
37 //Linear is N, where N is the size of the range [first, last).
```