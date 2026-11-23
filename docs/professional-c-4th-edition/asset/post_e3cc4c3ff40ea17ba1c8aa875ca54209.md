
The type of p is const pair<int, int>&. The output is as follows:

```
4 -> 40
5 -> 50
6 -> 60
```

The following example shows how to use the `for_each()` algorithm and a lambda expression to calculate the sum and the product of a range of elements at the same time. Note that the lambda expression explicitly captures only those variables it needs. It captures them by reference; otherwise, changes made to `sum` and `product` in the lambda expression would not be visible outside the lambda.

```cpp
vector<int> myVector;
populateContainer(myVector);

int sum = 0;
int product = 1;
for_each(cbegin(myVector), cend(myVector),
         [&sum, &product](int i){
             sum += i;
             product *= i;
         });
cout << "The sum is " << sum << endl;
cout << "The product is " << product << endl;
```

This example can also be written with a functor in which you accumulate information that you can retrieve after `for_each()` has finished processing each element. For example, you could calculate both the sum and product of the elements in one pass by writing a functor `SumAndProduct` that tracks both at the same time:

```cpp
class SumAndProduct
{
public:
    void operator()(int value)
    {
        getSum() += value;
        getProduct() *= value;
    }
    int getSum() const { return mSum; }
    int getProduct() const { return mProduct; }
private:
    int mSum = 0;
    int mProduct = 1;
};

void SumAndProduct::operator()(int value)
{
    mSum += value;
    mProduct *= value;
}

int main()
{
    vector<int> myVector;
    populateContainer(myVector);
    SumAndProduct func;
    func = for_each(begin(myVector), cend(myVector), func);
    cout << "The sum is " << func.getSum() << endl;
    cout << "The product is " << func.getProduct() << endl;
    return 0;
}
```

You might be tempted to ignore the return value of for_each(), yet still try to read information from func after the call. However, that doesn't work because the functor is copied into the for_each(), and at the end, this copy is returned from the call. You must capture the return value in order to ensure correct behavior.

A final point about both for_each() and for_each_n(), discussed next, is that your lambda or callback is allowed to take its parameter by reference and modify it. That has the effect of changing values in the actual iterator range. The voter registration example later in this chapter shows a use of this capability.

## C++17 for_each_n

The for_each_n() algorithm requires a begin iterator of the range, the number of elements to iterate over, and a function callback. It returns an iterator equal to begin + n. As usual, it does not perform any bounds checking. Here is an example that only iterates over the first two elements of a map:

```cpp
map<int, int> myMap = { { 4, 40 }, { 5, 50 }, { 6, 60 } };
for_each_n(cbegin(myMap), 2, [] (const auto& p)
{ cout << p.first << "->" << p.second << endl; });
```

## Swap and Exchange Algorithms

The C++ Standard Library provides the following swap and exchange algorithms.

### swap

std::swap() is used to efficiently swap two values, using move semantics if available. Its use is straightforward:

```cpp
int a = 11;
int b = 22;
cout << "Before swap(): a = " << a << ", b = " << b << endl;
swap(a, b);
cout << "After swap(): a = " << a << ", b = " << b << endl;
```

The output is as follows:

```
Before swap(): a = 11, b = 22
After swap(): a = 22, b = 11
```

### exchange

std::exchange(), defined in <utility>, replaces a value with a new value and returns the old value, as in this example:

```cpp
int a = 11;
int b = 22;
cout << "Before exchange(): a = " << a << ", b = " << b << endl;
int returnedValue = exchange(a, b);
cout << "After exchange(): a = " << a << ", b = " << b << endl;
cout << "exchange() returned: " << returnedValue << endl;
```

The output is as follows:

```
Before exchange(): a = 11, b = 22
After exchange(): a = 22, b = 22
exchange() returned: 11
```

exchange() is useful in implementing move assignment operators. A move assignment operator needs to move the data from a source object to a destination object. Often, the data in the source object is nullified. Typically, this is done as follows. Suppose Foo has as data member a pointer to some raw memory, called mPtr:

```cpp
Foo& operator=(Foo&& rhs) noexcept
{
    // Check for self-assignment
    if (this == &rhs) { return *this; }
    // Free the old memory
    delete mPtr; mPtr = nullptr;
    // Move data
    mPtr = rhs.mPtr; // Move data from source to destination
    rhs.mPtr = nullptr; // Nullify data in source
    return *this;
}
```

The assignments to mPtr and to rhs.mPtr near the end of the method can be implemented using exchange() as follows:

```cpp
Foo& operator=(Foo&& rhs) noexcept
{
    // Check for self-assignment
    // (this == &rhs) { return *this; }
    // Free the old memory
    delete mPtr; mPtr = nullptr;
    //
    mPtr = exchange(rhs.mPtr, nullptr); // Move + nullify
    return *this;
}
```

## Partition Algorithms

partition_copy() copies elements from a source to two different destinations. The specific destination for each element is selected based on the result of a predicate, either true or false.

The returned value of partition_copy() is a pair of iterators: one iterator referring to one-past-the-last-copied element in the first destination range, and one iterator referring to one-past-the-last-copied element in the second destination range. These returned iterators can be used in combination with erase() to remove excess elements from the two destination ranges, just as in the earlier copy_if() example. The following example asks the user to enter a number of integers, which are then partitioned into two destination vectors: one for the even numbers and one for the odd numbers.

```cpp
vector<int> vec, vecOdd, vecEven;
populateContainer(vec);
vecOdd.resize(size(vec));
vecEven.resize(size(vec));
auto pairIters = partition_copy(cbegin(vec), cend(vec),
                                begin(vecEven), begin(vecOdd),
                                [](int i){ return i % 2 == 0; });
vecEven.erase(pairIters.first, end(vecEven));
vecOdd.erase(pairIters.second, end(vecOdd));
cout << "Even numbers: ";
for (const auto i : vecEven) { cout << i << " "; }
cout << "\nOdd numbers: ";
for (const auto i : vecOdd) { cout << i << " "; }
```

The output can be as follows:

```
Enter a number (0 to quit): 11
Enter a number (0 to quit): 22
Enter a number (0 to quit): 33
Enter a number (0 to quit): 44
Enter a number (0 to quit): 0
Even numbers: 22 44
Odd numbers: 11 33
```

The partition() algorithm sorts a sequence such that all elements for which a predicate returns true are before all elements for which it returns false, without preserving the original order of the elements within each partition. The following example demonstrates how to partition a vector into all even numbers followed by all odd numbers:

```cpp
vector<int> vec;
populateContainer(vec);
partition(begin(vec), end(vec), [](int i){ return i % 2 == 0; });
cout << "Partitioned result: ";
for (const auto i : vec) { cout << i << " "; }
```

The output can be as follows:

```
Enter a number (0 to quit): 55
Enter a number (0 to quit): 44
Enter a number (0 to quit): 33
Enter a number (0 to quit): 22
Enter a number (0 to quit): 11
Enter a number (0 to quit): 0
Partitioned result: 22 44 33 55 11
```

A couple of other partition algorithms are available. See Chapter 16 for a list.

## Sorting Algorithms

The Standard Library provides several variations of sorting algorithms. A "sorting algorithm" reorders the contents of a container such that an ordering is maintained between sequential elements of the collection. Thus, it applies only to sequential collections. Sorting is not relevant for ordered associative containers because they already maintain elements in a sorted order. Sorting is not relevant to the unordered associative containers either, because they have no concept of ordering. Some containers, such as `list` and `forward_list`, provide their own sorting methods, because these methods can be implemented more efficiently than a generic sorting mechanism. Consequently, the generic sorting algorithms are most useful for `vectors`, `deques`, `arrays`, and C-style arrays.

The `sort()` algorithm sorts a range of elements in O(N log N) time in general. Following the application of `sort()` to a range, the elements in the range are in nondecreasing order (lowest to highest), according to `operator<`. If you don't like that order, you can specify a different comparator, such as `greater`.

A variant of `sort()`, called `stable_sort()`, maintains the relative order of equal elements in a range, which means that it is less efficient than the `sort()` algorithm.

Here is an example of `sort()`:

```cpp
vector<int> vec;
populateContainer( vec );
sort( begin( vec ), end( vec ), greater<>() );
```

There is also `is_sorted()` and `is_sorted_until()`. `is_sorted()` returns true if a given range is sorted, while `is_sorted_until()` returns an iterator such that everything before this iterator is sorted.

## Binary Search Algorithms

There are several search algorithms that work only on sequences that are sorted, or that are at least partitioned on the element that is searched for. These algorithms are `binary_search()`, `lower_bound()`, `upper_bound()`, and `equal_range()`. The `lower_bound()`, `upper_bound()`, and `equal_range()` algorithms are similar to their method equivalents on the `map` and `set` containers. See Chapter 17 for an example on how to use them on such containers.

The `lower_bound()` algorithm finds the first element in a sorted range not less than (that is greater or equal to) a given value. It is often used to find at which position in a sorted `vector` a new value should be inserted, so that the vector remains sorted. Here is an example:

```cpp
vector<int> vec;
populateContainer( vec );
// Sort the container
sort( begin( vec ), end( vec ) );
cout << "Sorted vector: ";
for ( const auto& i : vec ) { cout << i << " "; }
cout << endl;
```
