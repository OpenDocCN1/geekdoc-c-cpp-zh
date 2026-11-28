```
afterward: 1 2 3
now:       3 2 1
3 1 2
2 3 1
2 1 3
1 3 2
1 2 3
afterward: 3 2 1
```

# 11.8.4 Shuffling Elements

# Shuffling Using the Random-Number Library

```
void
shuffle (RandomAccessIterator beg, RandomAccessIterator end,
         UniformRandomNumberGenerator&& eng)

void
random_shuffle (RandomAccessIterator beg, RandomAccessIterator end)

void
random_shuffle (RandomAccessIterator beg, RandomAccessIterator end,
                RandomFunc&& op)
```

+   - The first form, available since C++11, shuffles the order of the elements in the range [beg,end), using an engine eng as introduced by the random numbers and distributions library (see Section 17.1.2, page 912).
+   - The second form shuffles the order of the elements in the range [beg,end), using an implementation-defined uniform distribution random-number generator, such as the C function rand().
+   - The third form shuffles the order of the elements in the range [beg,end), using op. op is called with an integral value of difference_type of the iterator: op(max) which should return a random number greater than or equal to zero and less than max. Thus, it should not return max itself.
+   - For shuffle(), you should not pass an engine just temporarily created. See Section 17.1.1, page 911, for details.
+   - Before C++11, op was declared as RandomFunc&, so you couldn't pass a temporary value or an ordinary function.
+   - Complexity: linear (numElems-1 swaps).

Note that old global C functions, such as rand(), store their local states in a static variable. However, this has some disadvantages: For example, the random-number generator is inherently thread unsafe, and you can't have two independent streams of random numbers. Therefore, function objects provide