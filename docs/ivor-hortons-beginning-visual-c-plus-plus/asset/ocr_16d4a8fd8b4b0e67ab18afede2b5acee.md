Obviously, by using iter as the starting point for a new search, you could use the find() algorithm repeatedly to find all occurrences of a given value. Perhaps like this:

```
vector<int>::iterator iter = v.begin();
int value = 21, count = 0;
while ((iter = find(iter, v.end(), value)) != v.end())
{
    iter++;
    count++;
}
cout << "The vector contains " << count << " occurrences of " << value << endl;
```

This fragment searches the vector v for all occurrences of value. On the first loop iteration, the search starts at v.begin(). On subsequent iterations, the search starts at one past the previous position that was found. The loop will accumulate the total number of occurrences of value in v. You could also code the loop as a for loop:

```
for (iter = find(v.begin(), v.end(), value); iter != v.end(); )
    iter = find(iter, v.end(), value), ++count++;
```

Now the find operation is in the third loop control expression, and you increment iter after the result from the find() function is stored. In my view, the while loop is a better solution because it's easier to understand.

# # transform()

The transform() function comes in two versions. The first version applies an operation specified by a unary function object to a set of elements specified by a pair of iterators, and is of the form:

```
transform(InputIterator begin, InputIterator end,
           OutputIterator result, UnaryFunction f)
```

This version of transform() applies the unary function f to all elements in the range specified by the iterators begin and end, and stores the results, beginning at the position specified by the iterator result. The result iterator can be the same as begin, in which case the results will replace the original elements. The function returns an iterator that is one past the last result stored.

Here's an example:

```
double values[] = { 2.5, -3.5, 4.5, -5.5, 6.5, -7.5 };
vector<double> data(values, values+sizeof values/sizeof values[0]);
transform(data.begin(), data.end(), data.begin(), negate<double>());
```

The transform() function call applies a negate<double> function object to all the elements in the vector data. The results are stored back in data and overwrite the original values; so, after this operation the vector will contain:

```
-2.5, 3.5, -4.5, 5.5, -6.5, 7.5
```

Because the operation writes the results back to the data vector, the transform() function will return the iterator data.end().