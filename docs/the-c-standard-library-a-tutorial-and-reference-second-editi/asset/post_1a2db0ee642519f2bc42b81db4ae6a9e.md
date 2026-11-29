
The following example demonstrates how next_permutation() and prev_permutation() run through all permutations of the elements:

```cpp
// algo/permutation1.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
    vector<int> coll;
    INSERT_ELEMENTS(coll,1,3);
    PRINT_ELEMENTS(coll," on entry: ");

    // permute elements until they are sorted
    // - runs through all permutations because the elements are sorted now
    //   while (next_permutation(coll.begin(), coll.end())) {
    PRINT_ELEMENTS(coll, " ");

    PRINT_ELEMENTS(coll,"afterward: ");

    // permute until descending sorted
    // - this is the next permutation after ascending sorting
    // - so the loop ends immediately
    while (prev_permutation(coll.begin(), coll.end())) {
        PRINT_ELEMENTS(coll, " ");
    }
    PRINT_ELEMENTS(coll,"now: ");

    // permute elements until they are sorted in descending order
    // - runs through all permutations because the elements are sorted in descending order now
    while (prev_permutation(coll.begin(), coll.end())) {
        PRINT_ELEMENTS(coll, " ");
    }
    PRINT_ELEMENTS(coll,"afterward: ");
}
```

The program has the following output:

```
on entry: 1 2 3
1 2 3
2 1 3
2 3 1
3 1 2
3 2 1
afterward: 1 2 3
now:      3 2 1
3 1 2
2 3 1
2 1 3
1 3 2
1 2 3
afterward: 3 2 1
```

## 11.8.4 Shuffling Elements

### Shuffling Using the Random-Number Library

```cpp
void
shuffle (RandomAccessIterator beg, RandomAccessIterator end,
         UniformRandomNumberGenerator&& eng)
```

```cpp
void
random_shuffle (RandomAccessIterator beg, RandomAccessIterator end)
```

```cpp
void
random_shuffle (RandomAccessIterator beg, RandomAccessIterator end,
                RandomFunc&& op)
```

- The first form, available since C++11, shuffles the order of the elements in the range [beg,end), using an engine eng as introduced by the random numbers and distributions library (see Section 17.1.2, page 912).
- The second form shuffles the order of the elements in the range [beg,end), using an implementation-defined uniform distribution random-number generator, such as the C function rand().
- The third form shuffles the order of the elements in the range [beg,end), using op. op is called with an integral value of difference_type of the iterator. op(max) should return a random number greater than or equal to zero and less than max. Thus, it should not return max itself.
- For shuffle(), you should not pass an engine just temporarily created. See Section 17.1.1, page 911, for details.
- Before C++11, op was declared as RandomFunc&, so you couldn't pass a temporary value or an ordinary function.
- Complexity: linear (numElems-1 swaps).
- Note that old global C functions, such as rand(), store their local states in a static variable. However, this has some disadvantages: For example, the random-number generator is inherently thread unsafe, and you can't have two independent streams of random numbers. Therefore, function objects provide a better solution by encapsulating their local states as one or more member variables. For this reason, the algorithms change the state of the passed generator while generating a new random number.

The following example demonstrates how to shuffle elements by calling random_shuffle() without passing a random-number generator or by using shuffle():

```cpp
// algo/shuffle1.cpp
#include <cstdlib>
#include "algostuff.hpp"
using namespace std;
int main()
{
    vector<int> coll;
    INSERT_ELEMENTS(coll,1,9);
    PRINT_ELEMENTS(coll,"coll:  ");
    // shuffle all elements randomly
    random_shuffle (coll.begin(), coll.end());
    PRINT_ELEMENTS(coll,"shuffled: ");
    // sort them again
    sort (coll.begin(), coll.end());
    PRINT_ELEMENTS(coll,"sorted:  ");
    // shuffle elements with default engine
    default_random_engine dre;
    shuffle (coll.begin(), coll.end(), // range
             dre); // random-number generator
    PRINT_ELEMENTS(coll,"shuffled: ");
}
```

A possible (but not portable) output of the program is as follows:

```
coll:  1 2 3 4 5 6 7 8 9
shuffled: 8 2 4 9 5 7 3 6 1
sorted:  1 2 3 4 5 6 7 8 9
shuffled: 8 7 5 6 2 4 9 3 1
```

See Section 17.1, page 907, for details about engines you can pass to shuffle().

The following example demonstrates how to shuffle elements by using your own random-number generator passed to random_shuffle():

```cpp
// algo/randomshuffle1.cpp
#include <cstdlib>
#include "algostuff.hpp"
using namespace std;

class MyRandom {
public:
    ptrdiff_t operator() (ptrdiff_t max) {
        double tmp;
        tmp = static_cast<double>(rand());
        // static_cast<double>(RAND_MAX);
        return static_cast<ptrdiff_t>(tmp * max);
    }
};

int main()
{
    vector<int> coll;

    INSERT_ELEMENTS(coll,1,9);
    PRINT_ELEMENTS(coll,"coll: ");

    // shuffle elements with self-written random-number generator
    MyRandom rd;
    random_shuffle (coll.begin(), coll.end(),
                    rd);        // random-number generator

    PRINT_ELEMENTS(coll,"shuffled: ");
}
```

The call of random_shuffle() uses the self-written random-number generator rd(), an object of the auxiliary function object class MyRandom, which uses a random-number algorithm that often is better than the usual direct call of rand().⁴ Note that before C++11, you couldn't pass a temporary object as random-number generator:

```cpp
random_shuffle (coll.begin(), coll.end(),
                MyRandom());        // ERROR before C++11
```

Again, a possible but not portable output of the program is as follows:

```
coll:     1 2 3 4 5 6 7 8 9
shuffled: 1 8 6 2 4 9 3 7 5
```

See Section 17.1.1, page 912, for some general comments about the use of rand().

⁴ The way MyRandom generates random numbers is introduced and described in [Stroustrup:C++].

## 11.8.5 Moving Elements to the Front

```cpp
ForwardIterator
partition (ForwardIterator beg, ForwardIterator end,
UnaryPredicate op)
```

```cpp
BidirectionalIterator
stable_partition (BidirectionalIterator beg, BidirectionalIterator end,
UnaryPredicate op)
```

- Both algorithms move all elements in the range `[beg,end)` to the front, for which the unary predicate `op(elem)` yields true.
- Both algorithms return the first position for which `op()` yields false.
- The difference between `partition()` and `stable_partition()` is that the algorithm `stable_partition()` preserves the relative order of elements that match the criterion and those that do not.
- You could use this algorithm to split elements into two parts according to a sorting criterion. The `nth_element()` algorithm has a similar ability. See Section 11.2.2, page 514, for a discussion of the differences between these algorithms and `nth_element()`.
- Note that `op` should not change its state during a function call. See Section 10.1.4, page 483, for details.
- Before C++11, `partition()` required bidirectional iterators instead of forward iterators and guaranteed at most `numElems/2` swaps.
- Use `partition_copy()` (see Section 11.8.6, page 594) to copy elements into one destination range for fulfilling and one for not fulfilling a predicate (available since C++11).
- Complexity:
  - For `partition()`: linear (at most `numElems/2` swaps and `numElems` calls of `op()`) if bidirectional iterators or random-access iterators are used; at most `numElems` swaps if the iterators are only forward iterators).
  - For `stable_partition()`: linear if there is enough extra memory (`numElems` swaps and calls of `op()`); otherwise, n·log·n (`numElems` calls of `op()`) but `numElems*log(numElems)` swaps).

The following program demonstrates the use of and the difference between `partition()` and `stable_partition()`:

```cpp
// algo/partition1.cpp
#include "algostuff.hpp"
using namespace std;

int main()
{
    vector<int> coll1;
    vector<int> coll2;

    INSERT_ELEMENTS(coll1,1,9);
    INSERT_ELEMENTS(coll2,1,9);
    PRINT_ELEMENTS(coll1,"coll1: ");
    PRINT_ELEMENTS(coll2,"coll2: ");
    cout << endl;

    // move all even elements to the front
    vector<int>::iterator pos1, pos2;
    pos1 = partition (coll1.begin(), coll1.end(), // range
                      [](int elem){               // criterion
                          return elem%2==0;
                      });
    pos2 = stable_partition(coll2.begin(), coll2.end(), // range
                            [](int elem){               // criterion
                                return elem%2==0;
                            });

    // print collections and first odd element
    PRINT_ELEMENTS(coll1,"coll1: ");
    cout << "first odd element: " << *pos1 << endl;
    PRINT_ELEMENTS(coll2,"coll2: ");
    cout << "first odd element: " << *pos2 << endl;
}
```

The program has the following output:

```
coll1: 1 2 3 4 5 6 7 8 9
coll2: 1 2 3 4 5 6 7 8 9

coll1: 8 2 6 4 5 3 7 1 9
first odd element: 5
coll2: 2 4 6 8 1 3 5 7 9
first odd element: 1
```

As this example shows, stable_partition(), unlike partition(), preserves the relative order of the even and the odd elements.
