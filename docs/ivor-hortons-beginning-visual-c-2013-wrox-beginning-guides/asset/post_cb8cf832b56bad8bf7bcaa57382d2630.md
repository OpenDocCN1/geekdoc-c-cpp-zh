
Executing this fragment produces the output:

```
Maximum length of strings vector: 153391689
```

The maximum length is returned as type vector<string>::size_type. Note that the maximum length of a vector will depend on the type of element stored. If you try this with a vector storing values of type int, you will get 1073741823 as the maximum length, and for a vector values of type double it is 536870911.

You can increase or decrease the size of a vector by calling its resize() function. If you specify a new size that is less than the current size, sufficient elements will be deleted from the end of the vector to reduce it to its new size. If the new size is greater than the old, new elements will be added to the end of the vector to increase its length to the new size. Here's code illustrating this:

```
vector<int> values(5, 66); // Contains 66 66 66 66 66
values.resize(7, 88); // Contains 66 66 66 66 66 88 88
values.resize(10); // Contains 66 66 66 66 66 88 88 0 0 0
values.resize(4); // Contains 66 66 66 66
```

The first argument to resize() is the new size. The second argument, when it is present, is the value to be used for new elements that need to be added to make up the new size. If you are increasing the size and you don't specify a value for new elements, the default value will be used. In the case of a vector storing objects of a class type, the default value will be the object produced by the no-arg constructor for the class.

## TRY IT OUT Exploring the Size and Capacity of a Vector

This example exercises some of the ways you have seen for creating a vector and shows how the capacity changes as you add elements:

```
// Ex10_01.cpp
// Exploring the size and capacity of a vector
#include <iostream>
#include <vector>
using std::vector;
// Template function to display the size and capacity of any vector
template<class T>
void listInfo(const vector<T>& v)
{
    std::cout << "Container capacity: " << v.capacity()
    << " size: " << v.size() << std::endl;
}
int main()
{
    // Basic vector creation
    vector<double> data;
    listInfo(data);

data.reserve(100);
std::cout << "After calling reserve(100): " << std::endl;
listInfo(data);

vector<int> numbers(10, -1); // Create a vector with 10 elements and initialize it
std::cout << "The initial values are: ";
for(auto n : numbers) // You can use the range-based for loop with a vector
    std::cout << " " << n;
std::cout << std::endl << std::endl;

// See how adding elements affects capacity increments
auto oldC = numbers.capacity(); // Old capacity
auto newC = oldC; // New capacity after adding element
listInfo(numbers);
for(int i {}; i < 1000; i++)
{
    numbers.push_back(2*i);
    newC = numbers.capacity();
    if(oldC < newC) // Only output when capacity increases
    {
        oldC = newC;
        listInfo(numbers);
    }
}
```

This example produces the following output:

```
Container capacity: 0 size: 0
After calling reserve(100):
Container capacity: 100 size: 0
The initial values are: -1 -1 -1 -1 -1 -1 -1 -1 -1 -1
Container capacity: 10 size: 10
Container capacity: 15 size: 11
Container capacity: 22 size: 16
Container capacity: 33 size: 24
Container capacity: 49 size: 32
Container capacity: 73 size: 50
Container capacity: 109 size: 74
Container capacity: 163 size: 110
Container capacity: 244 size: 164
Container capacity: 366 size: 245
Container capacity: 549 size: 367
Container capacity: 823 size: 550
Container capacity: 1234 size: 824
```

## How It Works

The #include directive for the vector header adds the definition for the vector<T> template to the source file.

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

The remaining statements in main() demonstrate how the capacity of a vector increases as you add elements. The first two statements create variables to store the current capacity and the new capacity after adding an element:

```
auto oldC = numbers.capacity(); // Old capacity
auto newC = oldC; // New capacity after adding element
```

After displaying the initial size and capacity, you execute the following loop:

```
for(int i {}; i < 1000; i++)
{
    numbers.push_back(2*i);
    newC = numbers.capacity();
    if(oldC != newC)
    {
        oldC = newC;
        listInfo(numbers);
    }
}
```

This loop calls push_back() for the numbers vector to add 1,000 elements. The if condition ensures that we only display the capacity and size when the capacity increases.

The output shows an interesting pattern in the way additional space is allocated in the container. As you would expect with the initial size and capacity at 10, the first capacity increase occurs when you add the 11th element. The increase in this case is half the capacity, so the capacity increases to 15. The next capacity increase is when the size reaches 15, and the increase is to 22, so the increment is again half the capacity. This process continues with each capacity increase being half the current capacity. Thus, you automatically get larger chunks of memory space allocated when required, the more elements the vector contains. On the one hand, this mechanism ensures that once the initial memory allocation in the container is occupied, you don't cause more memory to be allocated every time you add a new element. On the other hand, this implies that you should take care when reserving space for a large number of elements in a vector. If you create a vector that provides for 100,000 elements initially, for example, exceeding this by one element will cause space for another 50,000 to be allocated. In this sort of situation you could check for reaching the capacity, and use reserve() to increase the available memory by a less extravagant amount.

### Accessing the Elements in a Vector

You have already seen that you can access the elements in a vector by using the subscript operator, just as you would for an array. You can also use the at() member function where the argument is the index of the element you want to access. Here's how you could list the contents of the numbers vector in the previous example using at():

```
for(vector<int>::size_type i {}; i < numbers.size(); i++)
    std::cout << " " << numbers.at(i);
```

The operation of at() differs from the subscript operator, []. If you use a subscript with the subscript operator that is outside the valid range, the result is undefined. If you do the same with at(), an exception of type out_of_range will be thrown. If there's the potential for subscript values outside the legal range to arise, it's better to use the at() function and catch the exception than to allow the possibility for undefined results.
