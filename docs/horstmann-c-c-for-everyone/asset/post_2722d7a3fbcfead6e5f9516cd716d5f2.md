
## Syntax 6.3 Defining a Vector

![](img/a735f9b626e35f219906b2e4385b73b7_312_0.png)

## 6.7.1 Defining Vectors

When you define a vector, you specify the type of the elements in angle brackets, like this:
vector<double> values;

You can optionally specify the initial size. For example, here is a definition of a vector whose initial size is 10:
vector<double> values(10);

If you define a vector without an initial size, it has size 0. While there would be no point in defining an array of size zero, it is often useful to have vectors with initial size zero, and then grow them as needed.

In order to use vectors in your program, you need to include the <vector> header.

| Code | Description |
| :--- | :--- |
| `vector<int> numbers(10);` | A vector of ten integers. |
| `vector<string> names(3);` | A vector of three strings. |
| `vector<double> values;` | A vector of size 0. |
| `vector<double> values();` | Error: Does not define a vector. |
| `vector<int> numbers;
for (int i = 1; i <= 10; i++)
{
    numbers.push_back(i);
}` | A vector of ten integers, filled with 1, 2, 3, ..., 10. |
| `vector<int> numbers(10);
for (int i = 0; i < numbers.size(); i++)
{
    numbers[i] = i + 1;
}` | Another way of defining a vector of ten integers and filling it with 1, 2, 3, ..., 10. |

Use the size member function to obtain the current size of a vector.

You access the vector elements as values[i], just as you do with arrays.
The size member function returns the current size of a vector. In a loop that visits
all vector elements, use the size member function like this:

```
for (int i = 0; i < values.size(); i++)
{
    cout << values[i] << endl;
}
```

## 6.7.2 Growing and Shrinking Vectors

Use the push_back member function to add more elements to a vector.
Use pop_back to reduce the size.

If you need additional elements, you use the push_back function to add an element to
the end of the vector, thereby increasing its size by 1. The push_back function is a member
function that you must call with the dot notation, like this:
values.push_back(37.5);

After this call, the vector values in Figure 14 has size 3, and values[2] contains the
value 37.5.

![](img/a735f9b626e35f219906b2e4385b73b7_313_0.png)

Figure 14 Adding an Element with push_back

It is very common to start with an empty vector and use the push_back function to fill
it. For example,

```
vector<double> values; // Initially empty
values.push_back(32); // Now values has size 1 and element 32
values.push_back(54); // Now values has size 2 and elements 32, 54
values.push_back(37.5); // Now values has size 3 and elements 32, 54, 37.5
```

Another common use for the push_back member function is to fill a vector with input
values.

```
vector<double> values; // Initially empty
double input;
while (cin >> input)
{
    values.push_back(input);
}
```

Note how this input loop is much simpler than the one in Section 6.2.10.

Another member function, pop_back, removes the last element of a vector, shrinking
its size by one (see Figure 15):

```
values.pop_back();
```

![](img/a735f9b626e35f219906b2e4385b73b7_314_0.png)

## 6.7.3 Vectors and Functions

Vectors can occur as function arguments and return values.

You can use vectors as function arguments in exactly the same way as any other values. For example, the following function computes the sum of a vector of floating-point numbers:

```
double sum(vector<double> values)
{
    double total = 0;
    for (int i = 0; i < values.size(); i++)
    {
        total = total + values[i];
    }
    return total;
}
```

Use a reference parameter to modify the contents of a vector.

This function visits the vector elements, but it does not modify them. If your function modifies the elements, use a reference parameter. The following function multiplies all values of a vector with a given factor.

```
void multiply(vector<double>& values, double factor) // Note the &
{
    for (int i = 0; i < values.size(); i++)
    {
        values[i] = values[i] * factor;
    }
}
```

Some programmers use a constant reference (see Special Topic 5.2) for vector parameters that are not modified, for example:

```
double sum(const vector<double>& values) // const & added for efficiency
```

A function can return a vector.

A function can return a vector. Again, vectors are no different from any other values in this regard. Simply build up the result in the function and return it. In this example, the squares function returns a vector of squares from 0^2 up to (n-1)^2:

```
vector<int> squares(int n)
{
    vector<int> result;
    for (int i = 0; i < n; i++)
    {
        result.push_back(i * i);
    }
    return result;
}
```

As you can see, it is easy to use vectors with functions—there are no special rules to keep in mind.

## 6.7.4 Vector Algorithms

Most of the algorithms in Section 6.2 apply without change to vectors—simply replace size of values with values.size(). In this section, we discuss which of the algorithms are different for vectors.

### Copying

As discussed in Section 6.2.2, you need an explicit loop to make a copy of an array. It is much easier to make a copy of a vector. You simply assign it to another vector. Consider this example:

```
vector<int> squares;
for (int i = 0; i < 5; i++) { squares.push_back(i * i); }
vector<int> lucky_numbers; // Initially empty
lucky_numbers = squares; // Now lucky_numbers contains the same elements as squares
```

### Finding Matches

Section 6.2.6 shows you how to find the first match, but sometimes you want to have all matches. This is tedious with arrays, but simple using a vector that collects the matches. Here we collect all elements that are greater than 100:

```
vector<double> matches;
for (int i = 0; i < values.size(); i++)
{
   if (values[i] > 100)
      matches.push_back(values[i]);
}
```

### Removing an Element

When you remove an element from a vector, you want to adjust the size of the vector by calling the pop_back member function. Here is the code for removing an element at [pos] when the order doesn't matter.

```
int last_pos = values.size() - 1;
values[pos] = values[last_pos]; // Replace element at pos with last element
values.pop_back(); // Delete last element
```

When removing an element from an ordered vector, first move the elements, then reduce the size:

```
for (int i = pos + 1; i < values.size(); i++)
   values[i - 1] = values[i];
values.pop_back();
```

### Inserting an Element

Inserting an element at the end of a vector requires no special code. Simply use the push_back member function.

When you insert an element in the middle, you still want to call push_back so that the size of the vector is increased. Use the following code:

```
int last_pos = values.size() - 1;
values.push_back(values[last_pos]);
for (int i = last_pos; i > pos; i--)
    values[i] = values[i - 1];
values[pos] = new_element;
```

![](img/a735f9b626e35f219906b2e4385b73b7_316_0.png)

- 35. Define a vector of integers that contains the first five prime numbers (2, 3, 5, 7, and 11). Use push_back to add the elements.

- 36. Answer Self Check 35 without using push_back.

- 37. What is the contents of the vector names after the following statements?
```cpp
vector<string> names;
names.push_back("Ann");
names.push_back("Bob");
names.pop_back();
names.push_back("Cal");
```

- 38. Suppose you want to store a set of temperature measurements that is taken every five minutes. Should you use a vector or an array?

- 39. Suppose you want to store the names of the weekdays. Should you use a vector or an array of seven strings?

- 40. Write the header for a function that appends two vectors, yielding a third vector. Do not implement the function.

- 41. Consider this partially completed function that appends the elements of one vector to another.
```cpp
void append(vector<double>& target, vector<double>& source)
{
    for (int i = 0; i < source.size(); i++)
        target.push_back(source[i]);
}
```
Specify whether the parameters should be value or reference parameters.

**Practice It** Now you can try these exercises at the end of the chapter: R6.11, R6.25, P6.26, P6.27.

![](img/a735f9b626e35f219906b2e4385b73b7_316_1.png)

## Prefer Vectors over Arrays

For most programming tasks, vectors are easier to use than arrays. Vectors can grow and shrink. Even if a vector always stays the same size, it is convenient that a vector remembers its size. For a beginner, the sole advantage of an array is the initialization syntax. Advanced programmers sometimes prefer arrays because they are a bit more efficient. Moreover, you need to know how to use arrays if you work with older programs.
