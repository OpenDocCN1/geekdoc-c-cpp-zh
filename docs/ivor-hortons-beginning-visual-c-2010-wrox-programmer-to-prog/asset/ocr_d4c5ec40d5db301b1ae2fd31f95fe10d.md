The second version of transform() applies a binary function, with the operands coming from two ranges specified by iterators. The function is of the form:

```
transform(InputIterator1 begin1, InputIterator1 end1, InputIterator2 begin2,
OutputIterator result, BinaryFunction f)
```

The range specified by begin1 and end1 represents the set of left operands for the binary function f that is specified by the last argument. The range representing the right operands starts at the position specified by the begin2 iterator; an end iterator does not need to be supplied for this range because there must be the same number of elements as in the range specified by begin1 and end1. The results will be stored in the range, starting at the result iterator position. The result iterator can be the same as begin1 if you want the results stored back in that range, but it must not be any other position between begin1 and end1. Here's an example of how you might use this version of the transform() algorithm:

```
double values[] = { 2.5, -3.5, 4.5, -5.5, 6.5, -7.5 };
vector<double> data(values, values+ sizeof values/sizeof values[0]);
vector<double> squares(data.size());
transform(data.begin(), data.end(), data.begin(), squares.begin(), multiplies<double>());
ostream_iterator<double> out(cout, " ");
copy(squares.begin(), squares.end(), out);
```

You initialize the data vector with the contents of the values array. You then create a vector squares to store the results of the transform() operation with the same number of elements as data. The transform() function uses the multiplies<double>() function object to multiply each element of data by itself. The results are stored in the squares vector. The last two statements use an output stream iterator to list the contents of squares, which will be:

6.25 12.25 20.25 30.25 42.25 56.25

# LAMBDA EXPRESSIONS

A lambda expression is a C++ language capability that provides you with an alternative programming mechanism to function objects in many instances. Lambda expressions are not specific to STL, but they can be applied extensively in this context, which is why I chose to discuss them here. A lambda expression defines a function object without a name, and without the need for an explicit class definition. You would typically use a lambda expression as the means of passing a function as an argument to another function. A lambda expression is much easier to use and understand, and requires less code, than defining and creating a regular function object. Of course, it is not a replacement for function objects in general.

Let's consider an example. Suppose you want to calculate the cubes (x^3) of the elements in a vector containing numerical values. You could use the transform() operation for this, except that there is no function object to calculate cubes. You can easily create a lambda expression to do it, though: