Following the using declaration you have a definition of the listInfo() function template:

```
template<class T>
void listInfo(const vector<T>& v)
{
    std::cout << "Container capacity: " << v.capacity()
              << " size: " << v.size() << std::endl;
}
```

This template outputs the current capacity and size of any vector. You will often find it convenient to write function templates when working with the STL. The example shows how easy it is. The T template parameter determines the parameter type for the function. You call this function with a vector container as the argument. Specifying the parameter as the reference type, const vector<T>&, enables the function body to access the container you pass as the argument to the function directly. If you specified the parameter as type const vector<T>, then the vector would be copied each time the function is called, which could be time-consuming for a large vector container.

The first action in main() is to create a vector and output its size and capacity:

```
vector<double> data;
listInfo(data);
```

You can see from the output that the size and the capacity are both zero. Adding an element requires more space to be allocated.

Next, you call the reserve() function for the container:

```
data.reserve(100);
```

You can see from the output that the capacity is now 100 and the size is zero. This means that the container contains no elements but has memory allocated to accommodate up to 100 elements. Only when you add the 101st element will the capacity be increased automatically.

Next, you create another container with this statement:

```
vector<int> numbers(10, -1);
```

This creates a vector that contains 10 elements, each initialized with -1. To demonstrate that this is indeed the case, you output the elements in the container with the following loop:

```
for (auto n : numbers)
    std::cout << " " << n;
```

This demonstrates that the range-based for loop works with a vector.

Alternatively, you could write the loop using a regular for loop:

```
for(vector<int>::size_type i {}; i<numbers.size(); ++i)
    std::cout << " " << numbers[i];
```

You could also use an iterator to access the elements in the loop:

```
for(auto iter = begin(numbers); iter != end(numbers); ++iter)
    std::cout << " " << *iter;
```

The loop variable, iter, is an iterator of type vector<int>::iterator, that you initialize with the iterator returned by the begin() function. This is incremented on each loop iteration, and the loop ends when it reaches end(numbers), which points to one past the last element. Note how you dereference the iterator just like a pointer to get at the value of the element.