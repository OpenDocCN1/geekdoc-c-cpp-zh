
```
copy(setA, setA + 5, screen);                //Line 6
cout << endl;                                //Line 7
cout << "Line 8: setB: ";                    //Line 8
copy(setB, setB + 10, screen);               //Line 9
cout << endl;                                //Line 10
cout << "Line 11: setC: ";                   //Line 11
copy(setC, setC + 5, screen);                //Line 12
cout << endl;                                //Line 13
if (includes(setB, setB + 10, setA, setA + 5)) //Line 14
    cout << "Line 15: setA is a subset of "  //
         << "setB." << endl;                 //Line 15
else                                         //Line 16
    cout << "Line 17: setA is not a subset " //
         << "of setB." << endl;              //Line 17
if (includes(setB, setB + 10, setC, setC + 5)) //Line 18
    cout << "Line 19: setC is a subset of "  //
         << "setB." << endl;                 //Line 19
else                                         //Line 20
    cout << "Line 21: setC is not a subset " //
         << "of setB." << endl;              //Line 21
return 0;
}
```

## Sample Run:

```
Line 5: setA: A B C D E
Line 8: setB: A B C D E F I J K L
Line 11: setC: A E I O U
Line 15: setA is a subset of setB
Line 21: setC is not a subset of setB
```

The preceding output is self-explanatory. The details are left as an exercise for you.

The algorithm set_intersection is used to find the elements that are common to two ranges of elements. This algorithm has two forms, as shown by the following prototypes:

```
template <class inputItr1, class inputItr2,
class outputItr>
outputItr set_intersection(inputItr1 first1, inputItr1 last1,
inputItr2 first2, inputItr2 last2,
outputItr destFirst);
```

```
template <class inputItr1, class inputItr2,
class outputItr, class binaryPredicate>
outputItr set_intersection(inputItr1 first1, inputItr1 last1,
inputItr2 first2, inputItr2 last2,
outputItr destFirst,
binaryPredicate op);
```

Both forms create a sequence of sorted elements that are common to two sorted ranges, first1..last1-1 and first2..last2-1. The created sequence is placed in the container beginning at destFirst. Both forms return an iterator positioned one past the last element copied at the destination range. The first form assumes that the elements are in ascending order; the second form assumes that both ranges are sorted using the operation specified by op. The elements in the source ranges are not modified.

Suppose that:

```
setA[5] = {2, 4, 5, 7, 8};
setB[7] = {1, 2, 3, 4, 5, 6, 7};
setC[5] = {2, 5, 8, 8, 15};
setD[6] = {1, 4, 4, 6, 7, 12};
setE[7] = {2, 3, 4, 4, 5, 6, 10};
```

Then:

```
AIntersectB = {2, 4, 5, 7}
AIntersectC = {2, 5, 8}
DIntersectE = {4, 4, 6}
```

Notice that because 8 appears only once in setA, 8 appears only once in AIntersectC, even though 8 appears twice in setC. However, because 4 appears twice in both setD and setE, 4 also appears twice in DIntersectE.

The algorithm set_union is used to find the elements that are contained in two ranges of elements. This algorithm has two forms, as shown by the following prototypes:

```
template <class inputItr1, class inputItr2,
class outputItr>
outputItr set_union(inputItr1 first1, inputItr1 last1,
inputItr2 first2, inputItr2 last2,
outputItr destFirst);
```

```
template <class inputItr1, class inputItr2,
class outputItr, class binaryPredicate>
outputItr set_union(inputItr1 first1, inputItr1 last1,
inputItr2 first2, inputItr2 last2,
outputItr result,
binaryPredicate op);
```

Both forms create a sequence of sorted elements that appear in either two sorted ranges, first1..last1-1 or first2..last2-1. The created sequence is placed in the container beginning at destFirst. Both forms return an iterator positioned one past the last element copied at the destination range. The first form assumes that the elements are in ascending order. The second form assumes that both ranges are sorted using the operation specified by op. The elements in the source ranges are not modified.

Suppose that you have setA, setB, setC, setD, and setE as defined previously. Then:

- AunionB = {1, 2, 3, 4, 5, 6, 7, 8}
- AunionC = {2, 4, 5, 7, 8, 8, 15}
- BunionD = {1, 2, 3, 4, 4, 5, 6, 7, 12}
- DunionE = {1, 2, 3, 4, 4, 5, 6, 7, 10, 12}

Notice that because 8 appears twice in setC, it appears twice in AunionC. Because 4 appears twice in setD and setE, 4 appears twice in DunionE.

Example 21-28 illustrates how the functions set_union and set_intersection work.

## EXAMPLE 21-28

```
//STL set theory functions set_union and set_intersection
//(These functions assume that the elements in the given ranges
//are ordered according to some sorting criteria.

#include <iostream>
#include <algorithm>
#include <iterator>

using namespace std;

int main()
{
    int setA[5] = {2, 4, 5, 7, 8};
    int setB[7] = {1, 2, 3, 4, 5, 6, 7};
    int setC[5] = {2, 5, 8, 8, 15};
    int setD[6] = {1, 4, 4, 6, 7, 12};

    int AunionB[10];
    int AunionC[10];
    int BunionD[15];
    int AintersectB[10];
    int AintersectC[10];

    int *lastElem;

    ostream_iterator<int> screen(cout, " ");

    cout << "Line 12: setA = ";
    copy(setA, setA + 5, screen);
    cout << endl;

    cout << "Line 15: setB = ";
    copy(setB, setB + 7, screen);
    cout << endl;

    cout << "Line 18: setC = ";           //Line 18
    copy(setC, setC + 5, screen);      //Line 19
    cout << endl;                      //Line 20

    cout << "Line 21: setD = ";           //Line 21
    copy(setD, setD + 6, screen);      //Line 22
    cout << endl;                      //Line 23

    lastElem = set_union(setA, setA + 5,
             setB, setB + 7,
             AunionB);             //Line 24

    cout << "Line 25: Set AunionB: ";   //Line 25
    copy(AunionB, lastElem, screen);   //Line 26
    cout << endl;                      //Line 27

    lastElem = set_union(setA, setA + 5,
             setC, setC + 5,
             AunionC);             //Line 28

    cout << "Line 29: Set AunionC: ";   //Line 29
    copy(AunionC, lastElem, screen);   //Line 30
    cout << endl;                      //Line 31

    lastElem = set_union(setB, setB + 7,
             setD, setD + 6,
             BunionD);             //Line 32

    cout << "Line 33: Set BunionD: ";   //Line 33
    copy(BunionD, lastElem, screen);   //Line 34
    cout << endl;                      //Line 35

    lastElem = set_intersection(setA, setA + 5,
             setB, setB + 7,
             IntersectB);          //Line 36

    cout << "Line 37: Set AintersectB: "; //Line 37
    copy(AintersectB, lastElem, screen); //Line 38
    cout << endl;                      //Line 39

    lastElem = set_intersection(setA, setA + 5,
             setC, setC + 5,
             IntersectC);          //Line 40

    cout << "Line 41: Set AintersectC: "; //Line 41
    copy(AintersectC, lastElem, screen); //Line 42
    cout << endl;                      //Line 43

}
return 0;
```

## Sample Run:

```
Line 12: setA = 2 4 5 7 8
Line 15: setB = 1 2 3 4 5 6 7
Line 18: setC = 2 5 8 8 15
Line 21: setD = 1 4 4 6 7 12
Line 25: Set AunionB: 1 2 3 4 5 6 7 8
Line 29: Set AunionC: 2 4 5 7 8 8 15
Line 33: Set BunionD: 1 2 3 4 4 5 6 7 12
Line 37: Set AintersectB: 2 4 5 7
Line 41: Set AintersectC: 2 5 8
```

The preceding output is self-explanatory. The details are left as an exercise for you.

The algorithm `set_difference` is used to find the elements in one range of elements that do not appear in another range of elements. This algorithm has two forms, as shown by the following prototypes:

```
template <class InputIt1, class InputIt2,
class OutputIt>
OutputIt set_difference(InputIt1 first1, InputIt1 last1,
InputIt2 first2, InputIt2 last2,
OutputIt destFirst);
```

```
template <class InputIt1, class InputIt2,
class OutputIt, class BinaryPredicate>
OutputIt set_difference(InputIt1 first1, InputIt1 last1,
InputIt2 first2, InputIt2 last2,
OutputIt destFirst,
BinaryPredicate op);
```

Both forms create a sequence of sorted elements that are in the sorted range `first1...last1` but not in the sorted range `first2...last2-1`. The created sequence is placed in the container beginning with `destFirst`. Both forms return an iterator positioned one past the last element copied at the destination range. The first form assumes that the elements are in ascending order. The second form assumes that both ranges are sorted using the operation specified by `op`. The elements in the source ranges are not modified.

Suppose that:

```
setA = (2, 4, 5, 7, 8)
setC = (1, 5, 6, 8, 15)
setD = (2, 5, 5, 6, 9)
setE = (1, 5, 7, 9, 12)
```

Then:

```
AdifferenceC = (2, 4, 7)
DdifferenceE = (2, 5, 6)
```

Because 5 appears twice in `setD` but only once in `setE`, 5 appears once in `DdifferenceE`.
