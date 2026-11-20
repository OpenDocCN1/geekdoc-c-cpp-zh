
swap(array& right) swaps the current array with right. The current array and right must store the same type of elements and have the same size.

```cpp
array<int, 3> left = {1, 2, 3};
array<int, 3> right = {10, 20, 30};
left.swap(right); // Swap contents of left and right
```

You can use any of the comparison operators, <, <=, ==, !=, >, and >=, to compare two array containers as long as they store the same number of elements of the same type. Corresponding elements are compared in sequence to determine the result. For example, array1<array2 will result in true if array1 has the first occurring element that is less than the corresponding element in array2. Two arrays are equal if all corresponding elements are equal and unequal if any pair of corresponding elements differ.

Let's see an example of an array in use.

## TRY IT OUT Using an Array

This example creates an interesting series of values in array containers:

```cpp
// Ex10_04
// Using array containers
#include <iostream>
#include <iomanip>
#include <array>
#include <numeric>
using std::array;

// List array container contents
template<class T, size_t N>
void listValues(const array<T, N>& data)
{
   const int values_per_line {6};
   int count {};
   for(const auto& value: data)
   {
      std::cout << std::setw(14) << value;
      if(++count % values_per_line == 0)
         std::cout << std::endl;
   }
   std::cout << std::endl;
}

int main()
{
   // Create the famous Fibonacci series
   const size_t N {20};
   array<long, N> fibonacci {1L, 1L};
   for(size_t i {2}; i < fibonacci.size(); ++i)
      fibonacci[i] = fibonacci[i-1] + fibonacci[i-2];
   std::cout << "Fibonacci series is: " << std::endl;
   listValues(fibonacci);

   array<long, N> numbers;
   numbers.fill(99L);
   fibonacci.swap(numbers);
   std::cout << std::endl << "After swap fibonacci contains: " << std::endl;
   listValues(fibonacci);

   // Create the series for pi/4
   array<double, 120> series;
   double factor = {-1.0};
   for(size_t x {} ; x<series.size() ; ++x)
   {
       factor *= -1.0;
       series[x] = factor/(2*x+1);
   }
   std::cout << std::endl << "Series for pi is: " << std::endl;
   listValues(series);
   double result {std::accumulate(cbegin(series), cend(series), 0.0)};
   std::cout << "The series sum converges slowly to pi/4. The sum x 4 is: "
             << 4.0*result << std::endl;
}
```

I won't include the output here because there's quite a lot of it.

## How It Works

You create the first array container with 20 elements of type `long` with the first two initialized to `1L`. In the Fibonacci series, each element is the sum of the two preceding elements and the `for` loop sets the values for the array from the third element onwards. You output the contents of the array using the `listValues()` template function. This lists values of elements from an array container of any size that contains elements of any type that can be written to the standard output stream.

Next, you create the `numbers` container storing the same number of long elements as `fibonacci`. The elements are all set to `99L` using the `fill()` member function. You use the `swap()` member function to swap the contents of `numbers` and `fibonacci`, and the output shows that `fibonacci` now contains elements that are all 99.

The third container, `series`, contains 120 elements of type `double`. The values are set in the `for` loop to those of the Leibniz series that total π/4 if you sum an infinite number of them.

You sum the 120 elements using the `accumulate()` template function that is defined in the numeric header. The first argument is an iterator specifying the first container element, the second is an iterator specifying one past the last element, and the third argument is an initial value to which the values specified by the first two arguments are to be added. This function works with any sequence container that contains elements that support the `+` operator. There is another version of `accumulate()` that accepts a fourth argument that specifies the operation to be applied between elements if you don't want to add them. You specify the operation by a function object or lambda expression that defines a binary predicate.

You'll see from the output that the sum of the first 120 elements in the Leibniz series is fairly close to π/4.

## Double-ended Queue Containers

The double-ended queue container template, deque<T>, is defined in the deque header. A double-ended queue is very similar to a vector in that it can do everything a vector container can, and includes the same function members, but you can also add and delete elements efficiently at the beginning of the sequence as well as at the end. You could replace the vector in Ex10_02.cpp with a double-ended queue, and it would work just as well:

```cpp
std::deque<Person> people; // Double-ended queue of Person objects
```

The push_front() member function adds an element to the front of the container and you can delete the first element by calling pop_front(). There's also an emplace_front() member so if you were using a deque<Person> container in Ex10_02.cpp, you could add elements at the front instead of the back:

```cpp
people.emplace_front(firstname, secondname);
```

Using this statement to add elements, the order of elements in the double-ended queue would be the reverse of those in the vector.

Here are examples of constructors for a deque<T> container:

```cpp
deque<string> strings; // An empty container
deque<int> items(50); // 50 elements initialized to default value
deque<double> values(5, 0.5); // 5 elements of 0.5
deque<int> data(begin(items), end(items)); // Initialized with a sequence
deque<int> numbers {1, 3, 5, 7, 9, 11};
```

Although a double-ended queue is very similar to a vector and does everything a vector can do, it does have one disadvantage. Because of the additional capability, the memory management for a double-ended queue is more complicated than for a vector, so it will be slightly slower. Unless you need to add elements to the front of the container, a vector is a better choice. Let's see a double-ended queue in action.

## TRY IT OUT Using a Double-ended Queue

This example stores an arbitrary number of integers in a double-ended queue and then operates on them:

```cpp
// Ex10_05.cpp
// Using a double-ended queue
#include <iostream>
#include <deque>
#include <algorithm> // For sort<T>()
#include <numeric> // For accumulate<T>()
#include <functional> // For transparent operator functors

int main()
{
   std::deque<int> data;

   // Read the data
   std::cout << "Enter a series of non-zero integers separated by spaces."
             << " Enter 0 to end." << std::endl;
   int value {};
   while(std::cin >> value, value != 0)
       data.push_front(value);

   // Output the data
   std::cout << std::endl << "The values you entered are:" << std::endl;
   for(const auto& n : data)
       std::cout << n << " ";
   std::cout << std::endl;

   // Output the data using a reverse iterator
   std::cout << std::endl;
   for(auto riter = crbegin(data); riter != crend(data) ; ++riter)
       std::cout << *riter << " ";
   std::cout << std::endl;

   // Sort the data in descending sequence
   std::cout << std::endl << "In descending sequence the values you entered are." << std::endl;
   std::sort(begin(data), end(data), std::greater<>()); // Sort the elements
   for(const auto& n : data)
       std::cout << n << " ";
   std::cout << std::endl;

   // Calculate the sum of the elements
   std::cout << std::endl << "The sum of the elements in the queue is: "
       << std::accumulate(cbegin(data), cend(data), 0) << std::endl;
}
```

Here is some sample output from this program:

```
Enter a series of non-zero integers separated by spaces. Enter 0 to end.
405 302 1 23 67 34 56 111 56 99 77 82 3 23 34 111 89 0

The values you entered are:
89 111 34 23 3 82 77 99 56 111 56 34 67 23 3 1 302 405

In reverse order the values you entered are:
405 302 1 23 67 34 56 111 56 99 77 82 3 23 34 111 89

In descending sequence the values you entered are:
405 302 111 111 99 89 82 77 67 56 56 34 34 23 23 3 1

The sum of the elements in the queue is: 1573
```

## How It Works

You create the double-ended queue container at the beginning of main():

```cpp
std::deque<int> data;
```

The data container is empty to start with and the input is read in a while loop:

```cpp
int value {};
while(std::cin >> value, value != 0)
    data.push_front(value);
```
