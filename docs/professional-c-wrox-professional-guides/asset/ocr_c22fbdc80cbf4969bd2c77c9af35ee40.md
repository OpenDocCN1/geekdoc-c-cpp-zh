will use move semantics to avoid copying. This makes returning the vector by value in C++11 very efficient.

Here is some code that tests find_all(). The type of the all variable will be vector<vector<int>::iterator>. After finding iterators to all the elements, the test code counts the number of elements found, which is the number of iterators in all. Then, it iterates through the returned iterators, printing each element:

```
vector<int> vec = {3, 4, 5, 4, 5, 6, 7, 5, 8};
auto all = find_all(vec.begin(), vec.end(), [](int i){return i==5;});
cout << "Found " << all.size() << " matching elements: ";
for (auto it : all) {
    cout << *it << " ";
}
```

![](bbox=[0.05, 0.23, 0.09, 0.3])

Code snippet from WritingAlgorithms\FindAll.cpp

The output is as follows:

```
Found 3 matching elements: 5 5 5
```

# Iterator Traits

Some algorithm implementations need additional information about their iterators. For example, they might need to know the type of the elements referred to by the iterator in order to store temporary values, or perhaps they want to know whether the iterator is bidirectional or random access.

C++ provides a class template called iterator_traits that allows you to find this info. You instantiate the iterator_traits class template with the iterator type of interest, and access one of five typedefs: value_type, difference_type, iterator_category, pointer, and reference. For example, the following template function declares a temporary variable of the type to which an iterator of type IteratorType refers. Note the use of the typename keyword in front of the iterator_traits line. Chapter 12 explains that you must specify typename explicitly whenever you access a type based on one or more template parameters. In this case, the template parameter IteratorType is used to access the value_type type:

```
#include <iterator>
template <typename IteratorType>
void iteratorTraitsTest(IteratorType it)
{
    typename std::iterator_traits<IteratorType>::value_type temp;
    temp = *it;
    cout << temp << endl;
}
```

![](bbox=[0.05, 0.7, 0.09, 0.77])

Code snippet from WritingAlgorithms\IteratorTraitsTest.cpp