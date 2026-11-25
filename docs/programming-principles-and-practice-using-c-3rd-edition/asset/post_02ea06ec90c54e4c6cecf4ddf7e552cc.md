
## Postscript

Templates and exceptions are immensely powerful language features. They support programming techniques of great flexibility — mostly by allowing people to separate concerns, that is, to deal with one problem at a time. For example, using templates, we can define a container, such as vector, separately from the definition of an element type. Similarly, using exceptions, we can write the code that detects and signals an error separately from the code that handles that error. Given templates and exceptions, we completed our Vector by considering how to improve push_back(), resize(), and reserve() so that they handle construction and destruction in the presence of errors. Concepts allow us to provide well-defined interfaces for templates.

This page intentionally left blank

## Containers and Iterators

> Any problem in computer science can be solved
> with another layer of indirection.
> Except, of course,
> the problem of too many indirections.
> – David J. Wheeler

This chapter and the next two present the STL, the containers and algorithms part of the C++ standard library. The STL is an extensible framework for dealing with data in a C++ program. After a first simple example, we present the general ideals and the fundamental concepts. We discuss iteration, linked-list manipulation, and STL containers. The key notions of sequence and iterator are used to tie containers (data together with algorithms (processing). This chapter lays the groundwork for the general, efficient, and useful algorithms presented in Chapter 21. As an example, we present a framework for text editing as a sample application.

- §19.1 Storing and processing data
  - Working with data; Generalizing code; STL ideals
- §19.2 Sequences and iterators
  - Back to the Jack-and-Jill example
- §19.3 Linked lists
  - List operations: Iteration
- §19.4 Generalizing Vector yet again
  - Container traversal; insert() and erase(); Adapting our Vector to the STL
- §19.5 An example: a simple text editor
  - Lines; Iteration
- §19.6 vector, list, and string

### 19.1 Storing and processing data

Before looking into dealing with larger collections of data items, let’s consider a simple example that points to ways of handling a large class of data-processing problems. Jack and Jill are each measuring vehicle speeds, which they record as floating-point values. Jack was brought up as a C programmer and stores his values in an array and uses pointers, whereas Jill stores hers in a vector and relies on move semantics (§17.4.4). Now we’d like to use their data in our program. How might we do that?

We could have Jack’s and Jill’s programs write out the values to a file and then read them back into our program. That way, we are completely insulated from their choices of data structures and interfaces. Often, such isolation is a good idea, and if that’s what we decide to do we can use the techniques from Chapter 9 for input and a `vector<double>` for our calculations.

But what if using files isn’t a good option for the task we want to do? Let’s say that the data-gathering code is designed to be invoked as a function call to deliver a new set of data every second. Once a second, we call Jack’s and Jill’s functions to deliver data for us to process:

```cpp
double* get_from_jack(int count); // Jack fills an array and puts the number of elements in *count
vector<double> get_from_jill(); // Jill fills a vector
```

```cpp
void fct()
{
    int jack_count = 0;
    double* jack_data = get_from_jack(&jack_count);
    vector<double> jill_data = get_from_jill();
    // ... process ...
    delete[] jack_data;
}
```

Assume that we can rewrite Jack’s and Jill’s code or wouldn’t want to.

#### 19.1.1 Working with data

Clearly, this is a somewhat simplified example, but it is not dissimilar to a vast number of real-world problems. If we can handle this example elegantly, we can handle a huge number of common programming problems. The fundamental problem here is that we don’t control the way in which our "data suppliers" store the data they give us. It’s our job to either work with the data in the form in which we get it or to read it and store it the way we like better.

What do we want to do with that data? Sort it? Find the highest value? Find the average value? Find every value over 65? Compare Jill’s data with Jack’s? See how many readings there were? The possibilities are endless, and when writing a real program, we simply do the computation required. Here, we just want to do something to learn how to handle data and do computations involving lots of data. Let’s first do something really simple: find the element with the highest value in each data set. We can do that by inserting this code in place of the "... process ..." comment in fct():

```cpp
double h = -1;
double* jack_high; // jack_high will point to the element with the highest value
double* jill_high; // jill_high will point to the element with the highest value
```

```cpp
for (int i=0; i<jack_count; ++i)
 if (jack_data[i] < jack_high) {
 jack_high = jack_data[i]; // save address of largest element
 h = jack_data[i]; // update "largest element"
 }
```

```cpp
h = -1;
 for (double& x : jill_data)
 if (h > x) {
 jill_high = &x; // save address of largest element
 h = x; // update "largest element"
 }
```

```cpp
cout << "Jill's max: " << jill_high
 << ", Jack's max: " << *jack_high;
```

#### 19.1.2 Generalizing code

What we would like is a uniform way of accessing and manipulating data so that we don't have to write our code differently each time we get data presented to us in a slightly different way. Let's look at Jack's and Jill's code as examples of how we can make our code more abstract and uniform.

Obviously, what we do for Jack's data strongly resembles what we do for Jill's. However, there are annoying differences: Jack's traditional for-loop and subscription vs. Jill's range-for. We could eliminate the latter difference by using a traditional for-loop for Jill's data:

```cpp
vector<double>& v = jill_data;
 for (int i=0; i<v.size(); ++i)
 if (h<v[i]) {
 jill_high = &v[i];
 h = v[i];
 }
```

This is tantalizingly close to the code for Jack's data. What would it take to write a function that could do the calculation for Jill's data as well as for Jack's? We can think of several ways (see exercise 3), but for reasons of generality which will become clear over the next two chapters, we chose a solution based on pointers:

```cpp
double* high(double* first, double* last)
 // return a pointer to the element in [first:last) that has the highest value
{
double h = -1;
double* high;
for (double* p = first; p!=last; ++p)
    if (h < *p) {
        high = p;
        h = *p;
    }
return high;
}
```

Given that, we can write

```cpp
double* jack_high = high(jack_data,jack_data+jack_count);
double* jill_high = high(jill_data[0],jill_data[0]+jill_data.size());
```

This looks better. We don't introduce so many variables and we write the loop and the loop body only once (in high()). If we want to know the highest values, we can look at *jack_high and *jill_high. For example:

```cpp
cout << "Jill's max: " << *jill_high
    << "; Jack's max: " << *jack_high;
```

Note that high() relies on a vector storing its elements in an array, so that we can express our “find highest element” algorithm in terms of pointers into an array.

> TRY THIS
> 
> We left two potentially serious errors in this little program. One can cause a crash, and the other will give wrong answers if high() is used in many other programs where it might have been useful. The general techniques that we describe below will make them obvious and show how to systematically avoid them. For now, just find them and suggest remedies.

This high() function is limited in that it is a solution to a single specific problem:

- It works for arrays only. We rely on the elements of a vector being stored in an array, but there are many more ways of storing data, such as lists (§19.3) and maps (§20.2).
- It can be used for vectors and arrays of doubles, but not for arrays or vectors with other element types, such as vector<double> and char[10].
- It finds the element with the highest value, but there are many more calculations that we want to do on such data.

Let's explore how we can support this kind of calculation on sets of data in far greater generality.

Please note that by deciding to express our “find highest element” algorithm in terms of pointers, we “accidentally” generalized it to do more than we required: we can – as desired – find the highest element of an array or a vector, but we can also find the highest element in part of an array or in part of a vector. For example:

```cpp
vector<double>& v = *jill_data;
double* middle = &v[0]+v.size()/2;
double* high1 = high(&v[0], middle); // max of first half
double* high2 = high(middle, &v[0]+v.size()); // max of second half
// ...
```
