
When you want to specify a set of initial values for elements, you use an initializer list:

```
vector<int> values {100, 200, 300, 400};
```

This creates a vector containing four elements with the values from the list.

You can also create a vector with initial values for elements from an external array. For example:

```
double data[] {1.5, 2.5, 3.5, 4.5, 5.5, 6.5, 7.5, 8.5, 9.5, 10.5};
```

```
vector<double> mydata(data, data+8);
```

Here, the data array is created with 10 elements of type double, with the initial values shown. The second statement creates a vector storing elements of type double, with eight elements initially having the values corresponding to data[0] through data[7]. The arguments to the vector<double> constructor are pointers (and can also be iterators), where the first pointer points to the first initializing element in the array, and the second points to one past the last initializing element. Thus, the mydata vector will contain eight elements with initial values 1.5, 2.5, 3.5, 4.5, 5.5, 6.5, 7.5, 8.5.

Because the constructor in the previous fragment can accept either pointer or iterator arguments, you can initialize a vector when you create it with values from another vector that contains elements of the same type. You just supply the constructor with an iterator pointing to the first element you want to use as an initializer, plus a second iterator pointing to one past the last element you want to use.

```
vector<double> values(begin(mydata), end(mydata));
```

After executing this statement, the values vector will have elements that are duplicates of the mydata vector. As Figure 10-3 illustrates, the begin() template function returns a random access iterator that points to the first element in the argument, and end() returns a random access iterator pointing to one past the last element. A sequence of elements is typically specified in the STL by two iterators, one pointing to the first element and the other pointing to one past the last element, so you'll see this time and time again.

NOTE If you check the documentation, you'll see that the vector container and other sequence containers have begin() and end() member functions that you can call for a container object:

```
vector<double> values(mydata.begin(), mydata.end());
```

This does the same as the preceding statement, but I recommend that you use the non-member begin() and end() functions because they are more flexible. They work with arrays, strings and other containers. The rbegin(), rend(), cbegin(), and cend() template functions that I'll use later in this chapter also exist as members of container classes.

You can usually use non-member begin(), end(), and etc. functions without qualifying them with std because the compiler can deduce that the function is from the std namespace from the argument.

Because begin() and end() return random access iterators, you can modify what they point to when you use them. For a vector<T>, the type of the iterators that begin() and end() return is vector<T>::iterator, where T is the type of object in the vector. Most of the time you can use the auto keyword to specify the iterator type.

Here's a statement that creates a vector that is initialized with the third through the seventh elements from the mydata vector:

```
vector<double> values(begin(mydata)+2, end(mydata)-1);
```

Adding 2 to the first iterator makes it point to the third element in mydata. Subtracting 1 from the second iterator makes it point to the last element in mydata; remember that the second argument to the constructor is an iterator that points to a position that is one past the element to be used as the last initializer, so the object that the second iterator points to is not included in the set.

As I said earlier, it is pretty much standard practice in the STL to indicate a sequence of elements in a container by a begin iterator that points to the first element and an end iterator that points to one past the last element. This allows you to iterate over all the elements in a sequence by incrementing the begin iterator until it equals the end iterator. This means that the iterators only need to support the equality operator to allow you to walk through the sequence.

Occasionally, you may want to access the contents of a vector in reverse order. Calling the rbegin() function for a vector returns an iterator that points to the last element, while rend() points to one before the first element (that is, the position preceding the first element), as Figure 10-4 illustrates.

![](img/a15a882028969bf2beb78a417e3d0eec_533_0.png)

The iterators returned by rbegin() and rend() are called reverse iterators because they present the elements in reverse sequence. For a vector<T> container, reverse iterators are of type vector<T>::reverse_iterator. Figure 10-4 shows how adding a positive integer to the rbegin() iterator moves back through the sequence, and subtracting an integer from rend() moves forward through the sequence.

Here's how you could create a vector containing the contents of another vector in reverse order:

```
double data[] {1.5, 2.5, 3.5, 4.5, 5.5, 6.5, 7.5, 8.5, 9.5, 10.5};
vector<double> mydata(data, data+8);
vector<double> values(rbegin(mydata), rend(mydata));
```

Because you are using reverse iterators as arguments to the constructor in the last statement, the values vector will contain the elements from mydata in reverse order.

When you want to use iterators to access the elements in a vector but do not want to modify the elements you can use the cbegin() and cend() template functions that return const iterators. For example, suppose you want to list the squares of the integer values stored in a vector:

```
std::vector<int> mydata {1, 2, 3, 4, 5};
for(auto iter = std::cbegin(mydata); iter != std::cend(mydata); ++iter)
std::cout << *iter << " " << std::endl;
```

Using cbegin() and cend(), there is no possibility of modifying the elements in mydata accidentally within the loop. You also have the standalone template functions and container member functions crbegin() and crend() available that provide const reverse iterators.

## The Capacity and Size of a Vector Container

The capacity of a vector is the maximum number of objects it can currently accommodate without allocating more memory. The size is the number of objects actually stored in the container. Obviously the size cannot be greater than the capacity.

You can obtain the size and capacity of the data container by calling the size() and capacity() member functions. For example:

```
std::cout << "The capacity of the container is: " << data.capacity() << std::endl
<< "The size of the container is: " << data.size() << std::endl;
```

Calling capacity() for a vector returns the current capacity, and calling its size() function returns the current size, both values being returned as type vector<T>::size_type. This is an implementation-defined integer type that is defined within the vector<T> class template. To create a variable to store the value returned from the size() or capacity() function, you can specify it as type vector<T>::size_type, where you replace T with the type of object stored in the container.

The following fragment illustrates this:

```
vector<double> values;
vector<double>::size_type cap (values.capacity());
```

Of course, the auto keyword makes it much easier:

```
auto cap = values.capacity();
```

> NOTE The Visual C++ implementation of STL defines vector<T>::size_type as size_t, which is an unsigned integer type that is also the type for the result of the sizeof operator.

If the value returned by the size() function is zero, then clearly the vector contains no elements; thus, you can use it as a test for an empty vector. You can also call the empty() function for a vector to test for this:

```
if(values.empty())
std::cout << "No more elements in the vector.";
```

The empty() function returns a value of type bool that is true when the vector is empty and false otherwise.

You are unlikely to need it very often, but you can discover the maximum possible number of elements in a vector by calling its max_size() function. For example:

```
std::vector<std::string> strings;
std::cout << "Maximum length of strings vector: "
<< strings.max_size() << std::endl;
```
