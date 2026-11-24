This looks better. We don’t introduce so many variables and we write the loop and the loop body only once (in high()). If we want to know the highest values, we can look at “jack_high” and “jill_high”. For example:

```
cout << "Jill's max: " << *jill_high
<< "; Jack's max: " << *jack_high;
```

Note that high() relies on a vector storing its elements in an array, so that we can express our “find highest element” algorithm in terms of pointers into an array.

# TRY THIS

We left two potentially serious errors in this little program. One can cause a crash, and the other will give wrong answers if high() is used in many other programs where it might have been useful. The general techniques that we describe below will make them obvious and show how to systematically avoid them. For now, just find them and suggest remedies.

This high() function is limited in that it is a solution to a single specific problem:

+   It works for arrays only. We rely on the elements of a vector being stored in an array, but there are many more ways of storing data, such as lists and maps (see §20.4 and §21.6.1).

+   It can be used for vectors and arrays of doubles, but not for arrays or vectors with other element types, such as vector<double>> and char[10].

+   It finds the element with the highest value, but there are many more simple calculations that we want to do on such data.

Let's explore how we can support this kind of calculation on sets of data in far greater generality.

Please note that by deciding to express our “find highest element” algorithm in terms of pointers, we “accidentally” generalized it to do more than we required: we can – as desired – find the highest element of an array or a vector, but we can also find the highest element in part of an array or in part of a vector. For example:

```
// ...
vector<double>& v = *jill_data;
double* middle = &v[0]+v.size()/2;
double* high1 = high(&v[0], middle); // max of first half
double* high2 = high(middle, &v[0]+v.size())); // max of second half
// ...
```