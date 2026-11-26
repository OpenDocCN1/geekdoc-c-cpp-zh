# Quiz

+   1. Elements can be inserted in the middle of the list as they can be at either end. There is no gain or loss in performance due to position.

+   2. The specialty of the list is that operations such as these don’t invalidate existing iterators.

+   3. thelist.clear();
+   or
+   thelist.erase(thelist.begin(), thelist.end());

+   4. Yes, an overloaded version of the insert() function enables you to insert a range from a source collection.

# Exercises

+   1. This is like the solution for Exercise 1 for vector in Lesson 17, “STL Dynamic Array Classes.” The only change is that you use the list::insert() function as
+   List.insert(List.begin(), dataInput);

+   2. Store iterators to two elements in a list. Insert an element in the middle, using the list’s insert() function. Use the iterators to demonstrate that they are still able to fetch the values they pointed to before the insertion.

+   3. A possible solution is

```
#include <vector>
#include <list>
#include <iostream>

using namespace std;

int main()
{
    vector<int> vecData( 0, 10, 20, 30 );

    list<int> linkInts;

    // Insert contents of vector into beginning of list
    linkInts.insert(linkInts.begin(),
        vecData.begin(), vecData.end());

    cout << "The contents of the list are: ";

    list<int>::const_iterator element;
    for(element = linkInts.begin();
        element != linkInts.end();
        element++)
```