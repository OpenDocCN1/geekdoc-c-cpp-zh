
The constructor for an insert_iterator<T> iterator requires two arguments:

```cpp
insert_iterator<vector<int>> iter_anywhere(numbers, numbers.begin());
```

The second argument to the constructor is an iterator specifying where data is to be inserted — the start of the sequence, in this instance. You can use this iterator in exactly the same way as the previous one. Here's how you could insert a series of values into a vector container using this iterator:

```cpp
for(int i = 0; i < 100; i++)
    *iter_anywhere = i + 1;
```

This loop inserts the values from 1 to 100 in the numbers container at the beginning. After executing this, the first 100 elements will be 100, 99, and so on, through to 1.

You could also use the inserter() function to achieve the same result:

```cpp
for(int i = 0; i < 100; i++)
    inserter(numbers, numbers.begin()) = i + 1;
```

The first argument to inserter() is the container, and the second is an iterator identifying the position where data is to be inserted. The inserter iterators can be used in conjunction with the copy() algorithm in a particularly useful way. Here's how you could read values from cin and transfer them to a list<T> container:

```cpp
list<double> values;
cout << "Enter a series of values separated by spaces"
     << " followed by Ctrl+Z or a letter to end: " << endl;
istream_iterator<double> input(cin), input_end;
copy(input, input_end, back_inserter<list<double>>(values));
```

You first create a list container that stores double values. After a prompt for input, you create two input stream iterators for values of type double. The first iterator points to cin, and the second iterator is an end-of-stream iterator created by the default constructor. You specify the input to the copy() function with the two iterators; the destination for the copy operation is a back inserter iterator that you create in the third argument to the copy() function. The back inserter iterator adds the data transferred by the copy operation to the list container, values. This is quite powerful stuff. If you ignore the prompt, in three statements you can read an arbitrary number of values from the standard input stream and transfer them to a list container.

## Using Output Stream Iterators

Complementing the input stream iterator template, the ostream_iterator<T> template provides output stream iterators for writing objects of type T to an output stream. There are two constructors for creating an instance of the output stream iterator template. One creates an iterator that just transfers data to the destination stream:

```cpp
ostream_iterator<int> out(cout);
```

The type argument, int, to the template, specifies the type of data to be handled, while the constructor argument, cout, specifies the stream that will be the destination for data, so the out iterator can write value of type int to the standard output stream. Here's how you might use this iterator:

```cpp
int data[] = {1, 2, 3, 4, 5, 6, 7, 8, 9};
vector<int> numbers(data, data+9); // Contents 1 2 3 4 5 6 7 8 9
copy(numbers.begin(), numbers.end(), out);
```

The copy() algorithm is defined in the algorithm header copies the sequence of objects specified by the first two iterator arguments to the output iterator specified by the third argument. Here, the function copies the elements from the numbers vector to the out iterator, which will write the elements to cout. The result of executing this fragment will be:

```
123456789
```

As you can see, the values are written to the standard output stream with no spaces in between. The second output stream iterator constructor can improve on this:

```cpp
ostream_iterator<int> out(cout, ", ");
```

The second argument to the constructor is a string to be used as a delimiter for output values. If you use this iterator as the third argument to the copy() function in the previous fragment, the output will be:

```
1, 2, 3, 4, 5, 6, 7, 8, 9,
```

The delimiter string that you specify as a second constructor argument is written to the stream following each value.

Let's see how an output stream iterator works in practice.

## TRY IT OUT Using an Inserter Iterator

Suppose you want to read a series of integer values from cin and store them in a vector. You then want to output the values and their sum. Here's how you could do this with the STL:

![](img/cd2ccde59e96c04ece6f9813fb59cffa_762_0.png)

```cpp
// Ex10_13.cpp
// Using stream and inserter iterators
#include <iostream>
#include <numeric>
#include <vector>
#include <iterator>
#include <algorithm>
using std::cin;
using std::endl;
using std::vector;
using std::istream_iterator;
using std::ostream_iterator;
using std::back_inserter;
using std::accumulate;

int main()
{
    vector<int> numbers;
    cout << "Enter a series of integers separated by spaces"
         << " followed by Ctrl+Z or a letter: " << endl;

    istream_iterator<int> input(cin), input_end;
    ostream_iterator<int> out(cout, " ");

    copy(input, input_end, back_insert_iterator<vector<int>>(numbers));

    cout << "You entered the following values: " << endl;
    copy(numbers.begin(), numbers.end(), out);

    cout << endl << "The sum of these values is "
         << accumulate(numbers.begin(), numbers.end(), 0) << endl;

    return 0;
}
```

Here's an example of some output:

```
Enter a series of integers separated by spaces followed by Ctrl+Z or a letter:
1 2 3 4 5 6 7 8 9 10 11 12 13 14 15
You entered the following values:
1 2 3 4 5 6 7 8 9 10 11 12 13 14 15
The sum of these values is 120
```

## How It Works

After creating the numbers vector to store integers and issuing a prompt for input, you create three stream iterators:

```cpp
istream_iterator<int> input(cin), input_end;
ostream_iterator<int> out(cout, " ");
```

The first statement creates two input stream iterators for reading values of type int from the standard input stream, input and input_end, the latter being an end-of-stream iterator. The second statement creates an output stream iterator for transferring values of type int to the standard output stream, with the delimiter of a single space following each output value.

Data is read from cin and transferred to the vector container using the copy() algorithm:

```cpp
copy(input, input_end, back_insert_iterator<vector<int>>(numbers));
```

You specify the source of data for the copy operation by the two input stream iterators, input and input_end, and the destination for the copy operation is a back inserter iterator for the numbers container. Thus, the copy operation will transfer data values from cin to the numbers container via the back inserter.

You output the values that have been stored in the container using another copy operation:

```cpp
copy(numbers.begin(), numbers.end(), out);
```

Here the source for the copy is specified by the begin() and end() iterators for the container, and the destination is the output stream iterator, out. This operation will therefore write the data from numbers to cout, with the values separated by a space.

Finally, you calculate the sum of the values in the numbers container in the output statement using the accumulate() algorithm:

```cpp
cout << endl << "The sum of these values is "
     << accumulate(numbers.begin(), numbers.end(), 0) << endl;
```

You specify the range of values to be summed by the begin() and end() iterators for the container, and the initial value for the sum is zero. If you wanted the average rather than the sum, this is easy too, using the expression:

```cpp
accumulate(numbers.begin(), numbers.end(), 0)/numbers.size()
```

## MORE ON FUNCTION OBJECTS

The functional header defines an extensive set of templates for creating function objects that you can use with algorithms and containers. I won't discuss them in detail, but I'll summarize the most useful ones. The function objects for comparisons are shown in the following table.

| FUNCTION OBJECT TEMPLATE | DESCRIPTION |
| :--- | :--- |
| `less<T>` | Creates a binary predicate representing the `<` operation between objects of type `T`. For example, `less<string>()` defines a function object for comparing objects of type `string`. |
| `less_equal<T>` | Creates a binary predicate representing the `<=` operation between objects of type `T`. For example, `less_equal<double>()` defines a function object for comparing objects of type `double`. |
| `equal<T>` | Creates a binary predicate representing the `==` operation between objects of type `T`. |
| `not_equal<T>` | Creates a binary predicate representing the `!=` operation between objects of type `T`. |
| `greater_equal<T>` | Creates a binary predicate representing the `>=` operation between objects of type `T`. |
| `greater<T>` | Creates a binary predicate representing the `>` operation between objects of type `T`. |
| `not2<B>` | Creates a binary predicate that is the negation of a binary predicate of type `B`. For example, `not2(less<int>())` creates a binary predicate for comparing objects of type `int` that returns `true` if the left operand is not less than the right operand. The template type parameter value `B` is deduced from the type of the constructor argument. |
