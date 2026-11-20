
## Sample Run:

```
Line 3: isEqual = 1
Line 10: "Hello" is not greater than "There"
Line 15: vecList: 2 3 4 5 1 7 8 9
Line 20: In vecList, the first set of out-of-order elements is: 5 1
Line 21: In vecList, the first out-of-order element is at position 4
```

Table 21-28 describes the logical STL function objects.

## TABLE 21-28 Logical STL Function Objects

| Function object name | Effect |
| :--- | :--- |
| `logical_not<Type>` | Returns `true` if its operand evaluates to `false`; otherwise, it returns `false`. This is a unary function object. |
| `logical_and<Type>` | Returns `true` if both of its operands evaluate to `true`; otherwise, it returns `false`. This is a binary function object. |
| `logical_or<Type>` | Returns `true` if at least one of its operands evaluates to `true`; otherwise, it returns `false`. This is a binary function object. |

## PREDICATES

Predicates are special types of function objects that return Boolean values. There are two types of predicates: unary and binary. Unary predicates check a specific property for a single argument; binary predicates check a specific property for a pair—that is, two arguments. Predicates are typically used to specify searching or sorting criteria. In the STL, a predicate must always return the same result for the same value. Therefore, the functions that modify their internal states cannot be considered predicates.

## Insert Iterator

Consider the following statements:

```
int list[5] = {1, 3, 6, 9, 12}; //Line 1
vector<int> vList; //Line 2
```

The statement in Line 1 declares and initializes list to be an array of five components. The statement in Line 2 declares vList to be a vector. Because no size is specified for vList, no memory space is reserved for the elements of vList. Now suppose that we want to copy the elements of list into vList. The statement:

```
copy(list, list + 8, vList.begin());
```

will not work because no memory space is allocated for the elements of vList, and the copy function uses the assignment operator to copy the elements from the source to the destination. One solution to this problem is to use a for loop to step through the elements of list and use the function push_back of vList to copy the elements of list. However, there is a better solution, which is convenient and applicable whenever no memory space is allocated at the destination. The STL provides three iterators, called insert iterators, to insert the elements at the destination: back_inserter, front_inserter, and inserter.

- **back_inserter**: This inserter uses the push_back operation of the container in place of the assignment operator. The argument to this iterator is the container itself. For example, for the preceding problem, we can copy the elements of list into vList by using back_inserter as follows: `copy(list, list + 5, back_inserter(vList));`
- **front_inserter**: This inserter uses the push_front operation of the container in place of the assignment operator. The argument to this iterator is the container itself. Because the vector class does not support the push_front operation, this iterator cannot be used for the vector container.
- **inserter**: This inserter uses the container's insert operation in place of the assignment operator. There are two arguments to this iterator: the first argument is the container itself; the second argument is an iterator to the container specifying the position at which the insertion should begin.

The program in Example 21-14 illustrates the effect of inserters on a container.

## EXAMPLE 21-14

```cpp
//Inserters
#include <iostream>
#include <algorithm>
#include <iterator>
#include <vector>
#include <list>
using namespace std;
int main()
{
    int temp[8] = {1, 2, 3, 4, 5, 6, 7, 8};    //Line 1
    vector<int> vecList1;                      //Line 2
    vector<int> vecList2;                      //Line 3
    ostream_iterator<int> screenOut(cout, " ");    //Line 4
    copy(temp, temp + 8, back_inserter(vecList1));    //Line 5
    cout << "Line 6: vecList1: ";           //Line 6
    copy(vecList1.begin(), vecList1.end(),
         screenOut);                    //Line 7
    cout << endl;                      //Line 8
    copy(vecList1.begin(), vecList1.end(),
         inserter(vecList2, vecList2.begin())); //Line 9
    cout << "Line 10: vecList2: ";      //Line 10
    copy(vecList2.begin(), vecList2.end(),
         screenOut);                   //Line 11
    cout << endl;                     //Line 12
    list<int> tempList;                //Line 13
    copy(vecList2.begin(), vecList2.end(),
         front_inserter(tempList));     //Line 14
    cout << "Line 15: tempList: ";      //Line 15
    copy(tempList.begin(), tempList.end(),
         screenOut);                    //Line 16
    cout << endl;                      //Line 17
    return 0;
}
```

## Sample Run:

```
Line 6: vecList1: 1 2 3 4 5 6 7 8
Line 10: vecList2: 1 2 3 4 5 6 7 8
Line 15: tempList: 8 7 6 5 4 3 2 1
```

## STL Algorithms

The following sections describe most of the STL algorithms. For each algorithm, we give the function prototypes, a brief description of what the algorithm does, and a program showing how to use it. In the function prototypes, the parameter types indicate for which type of container the algorithm is applicable. For example, if a parameter is of type `randomAccessIterator`, then the algorithm is applicable only on random access type containers, such as vectors. Throughout, we use abbreviations such as `outputItr` to mean output iterator, `inputItr` to mean input iterator, `forwardItr` to mean forward iterator, and so on.

## The Functions fill and fill_n

The function `fill` is used to fill a container with elements; the function `fill_n` is used to fill in the next n elements. The element that is used as a filling element is passed as a parameter to these functions. Both of these functions are defined in the header file `algorithm`. The prototypes of these functions are:

```
template <class forwardItr, class Type>
void fill(forwardItr first, forwardItr last, const Type& value);
```

```
template <class forwardItr, class Size, class Type>
void fill_n(forwardItr first, Size n, const Type& value);
```

The first two parameters of the function fill are forward iterators specifying the starting and ending positions of the container; the third parameter is the filling element. The first parameter of the function fill_n is a forward iterator that specifies the starting position of the container, the second parameter specifies the number of elements to be filled, and the third parameter specifies the filling element. The program in Example 21-15 illustrates how to use these functions.

## EXAMPLE 21-15

```cpp
//STL functions fill and fill_n
#include <iostream>
#include <algorithm>
#include <iterator>
#include <vector>
using namespace std;
int main()
{
    vector<int> vecList(8);
    ostream_iterator<int> screen(cout, " "); //Line 1
    fill(vecList.begin(), vecList.end(), 2); //Line 2
    cout << "Line 4: After filling vecList "
         << "with 2s: "; //Line 4
    copy(vecList.begin(), vecList.end(), screen); //Line 5
    cout << endl; //Line 6
    fill_n(vecList.begin(), 3, 5); //Line 7
    cout << "Line 8: After filling the first three "
         << "elements with 5s: "; //Line 8
    cout << endl << " "; //Line 9
    copy(vecList.begin(), vecList.end(), screen); //Line 10
    cout << endl;
    return 0;
}
```

## Sample Run:

```
Line 4: After filling vecList with 2s: 2 2 2 2 2 2 2 2
Line 8: After filling first three elements with 5s:
5 5 5 2 2 2 2 2
```

The statements in Lines 1 and 2 declare vecList to be a sequence container of size 8 and screen to be an ostream iterator initialized to cout with the delimiter character space. The statement in Line 3 uses the function fill to fill vecList with 2; that is, all eight elements of vecList are set to 2. Recall that vecList.begin() returns an iterator to the first element of vecList, and vecList.end() returns an iterator to one past the last element of vecList. The statement in Line 5 outputs the elements of vecList using the copy function. The statement in Line 7 uses the function fill_n to store 5 in the elements of vecList. The first parameter of fill_n is vecList.begin(), which specifies the starting position to begin copying. The second parameter of fill_n is 3, which specifies the number of elements to be filled. The third parameter, 5, specifies the filling character. Therefore, 5 is copied into the first three elements of vecList. The statement in Line 9 outputs the elements of vecList.

## The Functions generate and generate_n

The functions generate and generate_n are used to generate elements and fill a sequence. These functions are defined in the header file algorithm. The prototypes of these functions are:

```
template <class forwardIt, class function>
void generate(forwardIt first, forwardIt last, function gen);

template <class forwardIt, class Size, class function>
void generate_n(forwardIt first, Size n, function gen);
```

The function generate fills a sequence in the range first...last-1, with successive calls to the function gen(). The function generate_n fills a sequence in the range first...first+n-1 that is starting at position first, with n successive calls to the function gen(). Note that gen can also be a pointer to a function. Moreover, if gen is a function, it must be a value-returning function without parameters. The program in Example 21-16 illustrates how to use these functions.

## EXAMPLE 21-16

```cpp
//STL Functions generate and generate_n

#include <iostream>
#include <algorithm>
#include <iterator>
#include <vector>

using namespace std;

int nextNum();
```
