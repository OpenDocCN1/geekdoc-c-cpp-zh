# Lists

Historically, we had only one list class in C++11. However, since C++11, two different list containers are provided by the STL: class list<> and class forward_list<>. Thus, the term list might refer to the specific class or be a general term for both list classes. However, to some extent, a forward list is just a restricted list and, in practice, this difference is not so important. So, when I use the term list I usually mean class list, which nevertheless often implies that abilities also apply to class forward_list<>. For specifics of class forward_list<>, I use the term forward list. So, this subsection discusses “ordinary” lists, which have been part of the STL since the beginning.

A list<> is implemented as a doubly linked list of elements. This means each element in the list has its own segment of memory and refers to its predecessor and its successor.

Lists do not provide random access. For example, to access the tenth element, you must navigate the first nine elements by following the chain of their links. However, a step to the next or previous element is possible in constant time. Thus, the general access to an arbitrary element takes linear time because the average distance is proportional to the number of elements. This is a lot worse than the amortized constant time provided by vectors and deques.

The advantage of a list is that the insertion or removal of an element is fast at any position. Only the links must be changed. This implies that moving an element in the middle of a list is very fast compared to moving an element in a vector or a deque.

The following example creates an empty list of characters, inserts all characters from ’a’ to ’z’, and prints all elements:

```
// stl/list1.cpp

#include <list>
#include <iostream>
using namespace std;

int main()
{
    list<char> coll;        // list container for character elements

    // append elements from ’a’ to ’z’
    for (char c=’a’; c<=’z’; ++c) {
        coll.push_back(c);
    }

    // print all elements:
    // - use range-based for loop
    for (auto elem : coll) {
        cout << elem << ’ ’;
    }
    cout << endl;
}
```