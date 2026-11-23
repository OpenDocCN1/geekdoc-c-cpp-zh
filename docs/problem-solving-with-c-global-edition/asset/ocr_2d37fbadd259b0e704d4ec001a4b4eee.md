However, when using the STL template classes, you are shielded from these implementation details. So, you simply think in terms of locations for the data (which may or may not be nodes) and iterators (not pointers). You can think of the arrows in Display 18.4 as indicating the directions for ++ (which is down) and -- (which is up in Display 18.4).

We wanted to present the template class slist to help give a context for the sequential containers. It corresponds to what we discussed most in Chapter 13, and it is the first thing that comes to the mind of most programmers when you mention linked lists. However, since the template class slist is not standard, we will discuss it no more. If your implementation offers the template class slist and you want to use it, the details are similar to those we describe for list, except that the decrement operators -- (prefix and postfix) are not defined for slist.

A simple program using the STL template class list is given in Display 18.5. The function push_back adds an element to the end of the list. Notice that for the list template class, the dereferencing operator gives you access to the data for reading and for changing the data. Also notice that with the list template class and all the template classes and iterators of the STL, all definitions are placed in the std namespace.

# DISPLAY 18.5 Using the list Template Class (part 1 of 2)

```
//Program to demonstrate the STL template class list.
#include <iostream>
#include <list>
using std::cout;
using std::endl;
using std::list;

int main()
{
   list<int> list_object;

   for (int i = 1; i <= 3; i++)
      list_object.push_back(i);

   cout << "List contains:\n";
   list<int>::iterator iter;
   for (iter = list_object.begin(); iter != list_object.end(); iter++)
      cout << *iter << " ";
   cout << endl;

   cout << "Setting all entries to 0.\n";
```