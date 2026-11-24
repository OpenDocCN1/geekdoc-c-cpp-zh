Those of you who are newer may remember that moment easily. Now that we are all on the same page, at one point, someone uses the great PrintSorted and passes a different STL container as an argument - for example, std::list. For consistency, we assume that there is another function sortedList, which declares a std::list and initializes this list with multiple unsorted values. After that sortedList passes the list to PrintSorted. I know, fairly easy. In code, we have this:

```
```cpp
void sortedList()
{
    std::list<int> 1(36, 2, 5);

    PrintSorted(1);
}
```
```

Now be honest to yourself, do or did you think that this code compiles? Don't bother looking for missing semicolon. The code is semantically correct. However, this code does not compile. Why? Well, because std::sort requires a container that fulfills the random_access_iterator concept. std::vector does, sadly std::list doesn't. Simply something we have to learn, whether we like it or not. std::list comes with a class method sort for sorting its data. If you try to compile the example with std::list calling PrintSorted, you get a lot of error output. On my machine 520 lines! The last line says 8 errors generated, yet the error output needs 519 lines to tell me that. The output consists of 32520 bytes. To be fair, a longer or shorter path to the compiler changes this a bit. Here are the first 13 lines for illustration:

```
```
In file included from
/usr/local/gcc/10.2.0/include/c++/10.2.0/algorithm:62
from main17.cpp:1:
/usr/local/gcc/10.2.0/include/c++/10.2.0/bits/stl_algo.h: In
instantiation of
'void std::sort(_RandomAccessIterator,
_RandomAccessIterator, _Compare)
[with _RandomAccessIterator = std::_List_iterator<int>;
_Compare = __gnu_cxx::__ops::_Iter_less_iter]'
/usr/local/gcc/10.2.0/include/c++/10.2.0/bits/stl_algo.h:4859:18:
```
```