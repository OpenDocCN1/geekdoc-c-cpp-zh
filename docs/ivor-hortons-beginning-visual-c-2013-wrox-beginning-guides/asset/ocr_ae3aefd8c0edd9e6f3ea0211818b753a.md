```
std::cout << "Enter integers separated by spaces then a letter to end."
               << std::endl;
std::istream_iterator<int> numbersInput (std::cin), numbersEnd;
std::cout << "The sum of the input values that you entered is "
          << std::accumulate(numbersInput, numbersEnd, 0) << std::endl;
```

This fragment outputs the sum of however many integers you enter. You will recall that the arguments to accumulate() are an iterator pointing to the first value in the sequence, an iterator pointing to one past the last value, and the initial value for the sum. Here, you are transferring data directly from cin to the algorithm.

The stream header defines the basic_istringstream<T> template that defines an object type that can access data from a stream buffer such as a string object. The header also defines the istringstream type as basic_istringstream<char>, which will be a stream of characters of type char. You can construct an istringstream object from a string object, which means you can read data from the string object, just as you read from cin. Because an istringstream object is a stream, you can pass it to an input iterator constructor and use the iterator to access the data in the underlying string buffer. Here's an example:

```
std::stringstream data ("# 2.4 2.5 3.6 2.2 1.6 7.6 8 94 95 1.1 1.4 32*");
std::istringstream input (data);
std::istream_iterator<double> begin(input), end;
std::cout << "The sum of the values from the data string is "
          << std::accumulate(begin, end, 0.0) << std::endl;
```

You create the istringstream object, input, from the string object, data, so you can read from data as a stream. You create two stream iterators that can access double values in the input stream, and you use these to pass the contents of the input stream to the accumulate() algorithm. Note that the type of the third argument to the accumulate() function determines the type of the result, so you must specify this as a value of type double to get the sum produced correctly. Let's try an example.

# TRY IT OUT Using an Input Stream Iterator

This example uses a stream iterator to read text from the standard input stream and transfer it to a map container to produce a word count for the text. Here's the code:

```
// Ex10_13.cpp
// A simple word collocation
#include <iostream>
#include <iomanip>
#include <string>
#include <map>
#include <iterator>

int main()
{
   std::map<std::string, int> words;      // Map to store words and word counts
   std::cout << "Enter some text, press Enter followed by Ctrl+Z"
             << " to end:\n"
             << std::endl;

   std::istream_iterator<std::string> stream_begin {std::cin}; // Stream iterator
```