
## EXAMPLE 21-18

```cpp
//STL Functions find_end and find_first_of

#include <iostream>
#include <algorithm>
#include <iterator>

using namespace std;

int main()
{
    int list1[10] = {12, 34, 56, 21, 34,
                     78, 34, 56, 12, 25};    //Line 1
    int list2[2] = {34, 56};                  //Line 2
    int list3[3] = {56, 21, 35};              //Line 3
    int list4[5] = {33, 48, 21, 34, 73};      //Line 4

    int* location;                            //Line 5

    ostream_iterator<int> screenOut(cout, " "); //Line 6

    cout << "Line 7: list1: ";
    copy(list1, list1 + 10, screenOut);       //Line 8
    cout << endl;                             //Line 9

    cout << "Line 10: list2: ";
    copy(list2, list2 + 2, screenOut);        //Line 10
    cout << endl;                             //Line 11

    //find_end
    location = find_end(list1, list1 + 10,
                        list2, list2 + 2);    //Line 13

    if (location != list1 + 10)               //Line 14
        cout << "Line 15: list2 is found in list 1. "
             << "The last occurrence of "
             << "list2 in list 1 is at position "
             << (location - list1) << endl;   //Line 15
    else                                      //Line 16
        cout << "Line 17: list2 is not in list1."
             << endl;                         //Line 17

    cout << "Line 18: list3: ";
    copy(list3, list3 + 3, screenOut);        //Line 19
    cout << endl;                             //Line 20

    location = find_end(list1, list1 + 10,
                        list3, list3 + 3);    //Line 21

    if (location != list1 + 10)
        cout << "Line 23: list3 is found in list1. "
             << "The last occurrence of list3 in "
             << "list 1 is at position "
             << (location - list1) << endl;        //Line 23
    else                                    //Line 24
        cout << "Line 25: list3 is not in list1."
             << endl;                            //Line 25

    //find_first_of
    cout << "Line 26: list4: ";                //Line 26
    copy(list4, list4 + 5, screenOut);         //Line 27
    cout << endl;                              //Line 28

    location = find_first_of(list1, list1 + 10,
                             list4, list4 + 5);  //Line 29

    if (location != list1 + 10)                //Line 30
        cout << "Line 31: The first element "
             << *location << " of list4 is found in "
             << " list 1 at position "
             << (location - list1) << endl;     //Line 31
    else                                    //Line 32
        cout << "Line 33: No element of list4 is "
             << "in list1." << endl;            //Line 33

    return 0;
}
```

### Sample Run:

- Line 7: list1: 12 34 56 21 34 78 34 56 12 25
- Line 10: list2: 34 56
- Line 15: list2 is found in list 1. The last occurrence of
- list2 in list 1 is at position 6
- Line 18: list3: 56 21 35
- Line 25: list3 is not in list1.
- Line 26: list4: 33 48 21 34 73
- Line 31: The first element 34 of list4 is found in
- list 1 at position 1

The statements in Lines 1 through 4 create and initialize the int arrays list1, list2, list3, and list4. The statements in Lines 5 and 6 declare an int pointer and an ostream iterator, respectively. The statements in Lines 8 and 11 output the values of list1 and list2. (In the output, see the lines marked Line 7 and Line 10.) The statement in Line 13 uses the function find_end to find the last occurrence of list2, as a subsequence, within list1. The last occurrence of list2 in list1 starts at position 6 (that is, at the seventh element). The statements in Lines 14 through 17 output the result of the search. (In the output, see Line 15.) The statement in Line 19 outputs list3. The statement in Line 21 uses the function find_end to find the last occurrence of list3, as a subsequence, within list1. Because list3 does not appear as a subsequence in list1, it is an unsuccessful search.

The statement in Line 27 outputs list4. The statement in Line 29 uses the function find_first_of to find the position in list1 where the first element of list4 is also an element of list1. The first element of list4, which is also an element of list1, is 33. Its position in list1 is 1, the second element of list1. The statements in Lines 30 through 33 output the result of the search. (In the output, see Line 31.)

## The Functions remove, remove_if, remove_copy, and remove_copy_if

The function remove is used to remove certain elements from a sequence, and the function remove_if is used to remove elements from a sequence by using some criteria. The function remove_copy copies the elements of a sequence into another sequence by excluding certain elements of the first sequence. Similarly, the function remove_copy_if copies the elements of a sequence into another sequence by excluding certain elements, using some criteria, of the first sequence. These functions are defined in the header file algorithm.

The prototypes of the functions remove and remove_if are:

```
template <class forwardIt, class Type>
forwardIt remove(forwardIt first, forwardIt last,
                 const Type& value);
```

```
template <class forwardIt, class unaryPredicate>
forwardIt remove_if(forwardIt first, forwardIt last,
                    unaryPredicate op);
```

The function remove removes each occurrence of a given element in the range first...last-1. The element to be removed is passed as the third parameter to this function. The function remove_if removes those elements, in the range first...last-1, for which the op(element) is true. Both of these functions return forwardIt, which points to the position after the last element of the new range of elements. These functions do not modify the size of the container; in fact, the elements are moved to the beginning of the container. For example, if the sequence is {3, 7, 2, 5, 7, 9} and the element to be removed is 7, then after removing 7, the resulting sequence is {3, 2, 5, 9, 9, 9}. The function remove returns a pointer to element 9 (which is after 5).

The program in Example 21-18 further illustrates the importance of this returned forwardIt. (See Lines 8, 10, 12, and 14.)

Let us now look at the prototypes of the functions remove_copy and remove_copy_if.

```
template <class inputIt, class outputIt, class Type>
outputIt remove_copy(inputIt first1, inputIt last1,
                     outputIt destFirst, const Type& value);
```

```
template <class inputItr, class outputItr, class unaryPredicate>
outputItr remove_copy_if(inputItr first1, inputItr last1,
outputItr destFirst,
unaryPredicate op);
```

The function remove_copy copies all of the elements in the range first1...last1-1, except the elements specified by value, into the sequence starting at the position destFirst. Similarly, the function remove_copy_if copies all of the elements in the range first1...last1-1, except for the elements for which op(element) is true, into the sequence starting at the position destFirst. Both of these functions return an outputItr, which points to the position after the last element copied.

The program in Example 21-19 shows how to use the functions remove, remove_if, remove_copy, and remove_copy_if.

## EXAMPLE 21-19

```
// STL Functions remove, remove_if, remove_copy, and
// remove_copy_if

#include <iostream>
#include <cctype>
#include <algorithm>
#include <iterator>
#include <vector>

using namespace std;

bool lessThanEqualTo50(int num);

int main()
{
 char cList[10] = {'A', 'a', 'A', 'B', 'A',
 'c', 'D', 'e', 'F', 'A'}; //Line 1

 vector<char> charList(cList, cList + 10); //Line 2
 vector<char>::iterator lastElem, newLastElem; //Line 3

 ostream_iterator<char> screen(cout, " "); //Line 4

 cout << "Line 6: Character list: "; //Line 5
 copy(charList.begin(), charList.end(), screen); //Line 6
 cout << endl;

 //remove
 lastElem = remove(charList.begin(),
 charList.end(), 'A'); //Line 8

 cout << "Line 9: Character list after "
 << "removing A: " //Line 9
