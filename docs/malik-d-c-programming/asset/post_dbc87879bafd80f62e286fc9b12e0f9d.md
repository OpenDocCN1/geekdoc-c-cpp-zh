
## TABLE 21-18 Operations to Insert or Delete Elements from a Set (continued)

| Expression | Effect |
| :--- | :--- |
| `ct.erase(elem);` | Deletes all of the elements with the value elem. The number of deleted elements is returned. |
| `ct.erase(position);` | Deletes the element at the position specified by the iterator position. No value is returned. |
| `ct.erase(beg, end);` | Deletes all of the elements starting at the position beg until the position end-1. Both beg and end are iterators. No value is returned. |
| `ct.clear();` | Deletes all of the elements from the container ct. After this operation, the container ct is empty. |

Example 21-9 shows the various operations on a set/multiset container.

## EXAMPLE 21-9

```
#include <iostream>
#include <set>
#include <string>
#include <iterator>
#include <algorithm>
#include <functional>

using namespace std;

int main()
{
    set<int> intSet; //Line 1
    set<int, greater<int> > intSetA; //Line 2
    set<int, greater<int> > ::iterator intGtIt; //Line 3
    ostream_iterator<int> screen(cout, " "); //Line 4
    intSet.insert(16); //Line 5
    intSet.insert(8); //Line 6
    intSet.insert(20); //Line 7
    intSet.insert(3); //Line 8
    cout << " Line 9: intSet: "; //Line 9
    copy(intSet.begin(), intSet.end(), screen); //Line 10
    cout << endl; //Line 11
    intSetA.insert(36); //Line 12
    intSetA.insert(84); //Line 13
    intSetA.insert(30); //Line 14
    intSetA.insert(39); //Line 15
    intSetA.insert(59); //Line 16
    intSetA.insert(238); //Line 17
    intSetA.insert(156); //Line 18

    cout << "Line 19: intSetA: "; //Line 19
    copy(intSetA.begin(), intSetA.end(), screen); //Line 20
    cout << endl; //Line 21

    intSetA.erase(59); //Line 22

    cout << "Line 23: After removing 59, intSetA: "; //Line 23
    copy(intSetA.begin(), intSetA.end(), screen); //Line 24
    cout << endl; //Line 25

    intGtIt = intSetA.begin(); //Line 26
    ++intGtIt; //Line 27
    ++intGtIt; //Line 28
    ++intGtIt; //Line 29

    intSetA.erase(intGtIt); //Line 30

    cout << "Line 31: After removing the fourth "
         << "element, " << endl
         << "intSetA: ";
    copy(intSetA.begin(), intSetA.end(), screen); //Line 32
    cout << endl; //Line 33

    set<int, greater<int> > intSetB(intSetA); //Line 34
    cout << "Line 35: intSetB: "; //Line 35
    copy(intSetB.begin(), intSetB.end(), screen); //Line 36
    cout << endl; //Line 37

    intSetB.clear(); //Line 38

    cout << "Line 39: After removing all elements, "
         << endl << "intSetB: ";
    copy(intSetB.begin(), intSetB.end(), screen); //Line 40
    cout << endl; //Line 41

    multiset<string, greater<string> > namesMultiSet; //Line 42
    multiset<string, greater<string> >::iterator iter; //Line 43

    ostream_iterator<string> pScreen(cout, " "); //Line 44

    namesMultiSet.insert("Donny"); //Line 45
    namesMultiSet.insert("Zippy"); //Line 46
    namesMultiSet.insert("Goofy"); //Line 47
    namesMultiSet.insert("Hungry"); //Line 48
    namesMultiSet.insert("Goofy"); //Line 49
    namesMultiSet.insert("Donny"); //Line 50
    cout << "Line 51: namesMultiSet: "; //Line 51
    copy(namesMultiSet.begin(), namesMultiSet.end(),
         screen); //Line 52
    cout << endl; //Line 53
    return 0;
}
```

### Sample Run:

Line 9: intSet: 3 8 16 20
Line 19: intSetA: 238 156 84 59 39 36 30
Line 23: After removing 59, intSetA: 238 156 84 39 36 30
Line 31: After removing the fourth element,
Line 35: intSetA: 238 156 84 36 30
Line 39: After removing all the elements,
Line 41: intSetB:
Line 51: namesMultiSet: Zippy Hungry Goofy Goofy Donny Donny

The statement in Line 1 declares intSet to be a set container. The statement in Line 2 declares intSetA to be a set container whose elements are to be arranged in descending order. The statement in Line 3 declares intGTIt to be a set iterator. The iterator intGTIt can process the elements of any set container whose elements are of type int and are arranged in descending order. The statement in Line 4 declares screen to be an ostream iterator that outputs the elements of any container whose elements are of type int.

The statements in Lines 5 through 8 insert 16, 8, 20, and 3 into intSet, and the statement in Line 10 outputs the elements of intSet. In the output, see the line marked Line 9; it contains the output of the statements in Lines 9 through 11.

The statements in Lines 12 through 18 insert 36, 84, 30, 39, 59, 238, and 156 into intSetA, and the statement in Line 20 outputs the elements of intSetA. In the output, see the line marked Line 19. It contains the output of the statements in Lines 19 through 21. Notice that the elements of intSetA appear in descending order.

The statement in Line 22 removes 59 from intSetA. After the statement in Line 26 executes, intGTIt points to the first element of intSetA. The statement in Line 27 advances intGTIt to the next element of intSetA. After the statement in Line 29 executes, intGTIt points to the fourth element of intSetA. The statement in Line 30 removes the element of intSetA pointed to by intGTIt. The meanings of the statements in Lines 34 through 41 are similar.

The statement in Line 42 declares namesMultiSet to be a container of type multiset. The elements in namesMultiSet are of type string and are arranged in descending order. The statement in Line 43 declares iter to be a multiset iterator.

The statements in Lines 45 through 50 insert Donny, Zippy, Goofy, Hungry, Goofy, and Donny into namesMultiSet. The statement in Line 52 outputs the elements of namesMultiSet.

## Container Adapters

The previous sections discussed several types of containers. In addition to the containers that work in a general framework, the STL provides containers to accommodate special situations. These containers, called **container adapters**, are adapted standard STL containers to work in a specific environment. The three container adapters are:

- Stacks
- Queues
- Priority queues

Container adapters do not support any type of iterator. That is, iterators cannot be used with these types of containers. The next two sections describe two types of container adapters: stack and queue.

## Stack

Chapter 17 discussed the data structure stack in detail. Because a stack is an important data structure, the STL provides a class to implement a stack in a program. The name of the class defining a stack is stack; the name of the header file containing the definition of the class stack is stack. Table 21-19 defines the various operations supported by the stack container class.

| Operation | Description |
| :--- | :--- |
| size | Returns the actual number of elements in the stack. |
| empty | Returns `true` if the stack is empty, `false` otherwise. |
| push(item) | Inserts a copy of `item` onto the stack. |
| top | Returns the top element of the stack, but does not remove the element from the stack. This operation is implemented as a value-returning function. |
| pop | Removes the top element of the stack. |

In addition to the operations size, empty, push, top, and pop, the stack container class provides relational operators to compare two stacks. For example, the relational operator == can be used to determine whether two stacks are identical.

The program in Example 21-10 illustrates how to use the stack container class.

## EXAMPLE 21-10

```
#include <iostream>
#include <stack>
using namespace std;
int main()
{
    stack<int> intStack; //Line 1
    intStack.push(16); //Line 2
    intStack.push(8); //Line 3
    intStack.push(20); //Line 4
    intStack.push(3); //Line 5
    cout << "Line 6: The top element of intStack: " << intStack.top() << endl; //Line 6
    intStack.pop(); //Line 7
    cout << "Line 8: After the pop operation, the top element of intStack: " << intStack.top() << endl; //Line 8
    cout << "Line 9: intStack elements: "; //Line 9
    while (!intStack.empty()) //Line 10
    {
        cout << intStack.top() << " "; //Line 11
        intStack.pop(); //Line 12
    }
    cout << endl; //Line 13
    return 0;
}
```

### Sample Run:

Line 6: The top element of intStack: 3
Line 8: After the pop operation, the top element of intStack: 20
Line 9: intStack elements: 20 8 16

The preceding output is self-explanatory. The details are left as an exercise for you.
