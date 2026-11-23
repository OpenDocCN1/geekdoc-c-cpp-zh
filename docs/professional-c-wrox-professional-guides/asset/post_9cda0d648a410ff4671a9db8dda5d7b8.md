
```cpp
// If the containers were not equal, find out why not
auto miss = mismatch(myVector.begin(), myVector.end(),
                     myList.begin());
cout << "The following initial elements are " << endl;
cout << " " << sameInTheVectorAndTheList << endl;
for (auto i = myVector.begin(); i != miss.first; ++i)
    cout << *i << "\t";
cout << endl;
}
// Now order them.
if (lexicographical_compare(myVector.begin(), myVector.end(),
                            myList.begin(), myList.end())) {
    cout << "The vector is lexicographically first." << endl;
} else {
    cout << "The list is lexicographically first." << endl;
}
return 0;
}
```

Code snippet from NonModifyingAlgorithms\ComparisonAlgorithms.cpp

Here is a sample run of the program:

```
Populate the vector:
Enter a number (0 to quit): 5
Enter a number (0 to quit): 6
Enter a number (0 to quit): 7
Enter a number (0 to quit): 0
Populate the list:
Enter a number (0 to quit): 5
Enter a number (0 to quit): 6
Enter a number (0 to quit): 9
Enter a number (0 to quit): 8
Enter a number (0 to quit): 0
The following initial elements are the same in the vector and the list:
5 6
The vector is lexicographically first.
```

## Operational Algorithms

There is only one algorithm in this category: for_each(). However, it is one of the most useful algorithms in the STL. It executes a callback on each element of the range. You can use it with simple function callbacks or lambda expressions for things like printing every element in a container. Following is an example using a lambda expression and uniform initialization, printing the elements from the map:

```
map<int, int> myMap = {{4, 40}, {5, 50}, {6, 60}};
for_each(myMap.cbegin(), myMap.cend(), [](const pair<int, int>& p) {
    cout << p.first << "->" << p.second << endl;
});
```

Code snippet from NonModifyingAlgorithms\ForEachBasicLambda.cpp

The output is as follows:

4->40
5->50
6->60

Doing the same thing in pre-C++11 requires a separate function, and a pointer to it is given to for_each():

![](img/54b594caaf7430c479dc1b5dd490a4e6_520_0.png)

```
void printPair(const pair<int, int>& elem)
{
    cout << elem.first << "->" << elem.second << endl;
}
int main()
{
    map<int, int> myMap;
    myMap.insert(make_pair(4, 40));
    myMap.insert(make_pair(5, 50));
    myMap.insert(make_pair(6, 60));
    for_each(myMap.begin(), myMap.end(), printPair);
    return 0;
}
```

Code snippet from NonModifyingAlgorithms/ForEachBasic.cpp

A functor could be useful in the context of for_each() because for_each() returns a copy of the callback object, so you can accumulate information in your functor that you can retrieve after for_each() has finished processing each element. For example, you could calculate both the sum and product of elements in one pass by writing a functor SumAndProd that tracks both at the same time:

![](img/54b594caaf7430c479dc1b5dd490a4e6_520_1.png)

// The populateContainer() function is identical to the one shown earlier
// for comparison algorithms, so it is omitted here.
class SumAndProd : public unary_function<int, void>
{
public:
    SumAndProd() : sum(0), prod(1) {}
    void operator()(int elem)
    {
        sum += elem;
        prod *= elem;
    }
    int sum;
    int prod;
};

int main()
{
    vector<int> myVector;
    populateContainer(myVector);
    SumAndProd func;
    func = for_each(myVector.cbegin(), myVector.cend(), func);
    cout << "The sum is " << func.sum << endl;
    cout << "The product is " << func.prod << endl;
    return 0;
}
```

Code snippet from NonModifyingAlgorithms\SumAndProd.cpp

You might be tempted to ignore the return value of for_each(), yet still try to read information from func after the call. However, that doesn't work because func is passed-by-value into for_each(), so for_each() receives a copy of func. You must capture the return value in order to ensure correct behavior.

To show the power of C++11 lambda expressions, the preceding example using a functor to calculate the sum and product of a range can be modified to use a small lambda expression as follows. Note that the lambda expression captures all variables in its enclosing scope by reference with [&], otherwise changes made to sum and prod in the lambda expression would not be visible outside the lambda:

```
// The populateContainer() function is identical to the one shown earlier
// for comparison algorithms, so it is omitted here.
vector<int> myVector;
populateContainer(myVector);
int sum = 0;
int prod = 1;
for_each(myVector.cbegin(), myVector.cend(),
         [&](int i) {
             sum += i;
             prod *= i;
         });
cout << "The sum is " << sum << endl;
cout << "The product is " << prod << endl;
```

Code snippet from NonModifyingAlgorithms\SumAndProdLambda.cpp

A final point about for_each() is that your lambda or callback is allowed to take its argument by reference and modify it. That has the effect of changing values in the actual iterator range. The voter registration example later in this chapter shows a use of this capability.

## Modifying Algorithms

The STL provides a variety of modifying algorithms that perform tasks such as copying elements from one range to another, removing elements, or reversing the order of elements in a range.

The modifying algorithms all have the concept of source and destination ranges. The elements are read from the source range and added to or modified in the destination range. The source and destination ranges can often be the same, in which case the algorithm is said to operate in place.

Ranges from `maps` and `multimaps` cannot be used as destinations of modifying algorithms. These algorithms overwrite entire elements, which in a `map` consist of key/value pairs. However, `maps` and `multimaps` mark the key `const`, so it cannot be assigned to. Similarly, many implementations of `set` and `multiset` provide only `const` iteration over the elements, so you cannot generally use ranges from these containers as destinations of modifying algorithms either. Your alternative is to use an insert iterator, described in Chapter 17.

The section “Modifying Algorithms” in Chapter 11 lists all available modifying algorithms with a description. This section provides code examples for a number of those algorithms.

### C++11 iota

C++11 adds an `iota()` algorithm, defined in the `<numeric>` header file, which generates a sequence of values in the specified range starting with the specified value and applying `operator++` to generate each successive value. The following example shows how to use this new algorithm on a `vector` of integers, but note that it works on any element type that implements `operator++`:

```
vector<int> vec(10);
iota(vec.begin(), vec.end(), 5);
for (auto i : vec) cout << i << " ";
```

Code snippet from ModifyingAlgorithms\iota.cpp

The output is as follows:

5 6 7 8 9 10 11 12 13 14

### transform

The `transform()` algorithm is similar to `for_each()`, in that it applies a callback to each element in a range. The difference is that `transform()` expects the callback to generate a new element for each call, which it stores in the destination range specified. The source and destination ranges can be the same if you want `transform()` to replace each element in a range with the result from the call to the callback. For example, you could add 100 to each element in a `vector` like this:

```
// The populateContainer() function is identical to the one shown earlier
// for comparison algorithms, so it is omitted here.
vector<int> myVector;
populateContainer(myVector);
cout << "Vector contents are: " << endl;
for (auto i : myVector) cout << i << " ";
cout << endl;
transform(myVector.begin(), myVector.end(), myVector.begin(),
          [](int i) { return i + 100; });
```

```
cout << "The vector contents are: " << endl;
for (auto& i : myVector) cout << i << " ";
```

Code snippet from ModifyingAlgorithms\TransformLambda.cpp

Another form of transform() calls a binary function on pairs of elements in the range. The following example creates two vectors and uses transform() to calculate the sum of pairs of elements and store the result back in the first vector:

![](img/54b594caaf7430c479dc1b5dd490a4e6_523_0.png)

```
// The populateContainer() function is identical to the one shown earlier
// for comparison algorithms, so it is omitted here.
vector<int> vec1;
cout << "Vector1: " << endl;
populateContainer(vec1);
cout << "Vector2: " << endl;
vector<int> vec2;
populateContainer(vec2);
if (vec2.size() < vec1.size())
{
    cout << "Vector2 should be at least the same size as vector1." << endl;
    return 1;
}
// Create a lambda to print a vector
auto printVec = [](const vector<int>& vec) {
    for (auto& i : vec) cout << i << " ";
    cout << endl;
};
cout << "Vector1: "; printVec(vec1);
cout << "Vector2: "; printVec(vec2);
transform(vec1.begin(), vec1.end(),
    vec2.begin(), vec1.begin(),
    [](int a, int b) { return a + b; });
cout << "Vector1: "; printVec(vec1);
cout << "Vector2: "; printVec(vec2);
```

Code snippet from ModifyingAlgorithms\TransformLambdaBinary.cpp

The output could look as follows:

```
Vector1:
Enter a number (0 to quit): 1
Enter a number (0 to quit): 2
Enter a number (0 to quit): 0
Vector2:
Enter a number (0 to quit): 11
Enter a number (0 to quit): 22
Enter a number (0 to quit): 33
Enter a number (0 to quit): 0
Vector1: 1 2
```
