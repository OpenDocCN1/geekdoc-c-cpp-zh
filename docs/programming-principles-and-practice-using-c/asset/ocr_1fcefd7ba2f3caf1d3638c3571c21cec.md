Note that we eliminated the local variable `h` that we had used to hold the highest value seen so far. When we don’t know the name of the actual type of the elements of the sequence, the initialization by –1 seems completely arbitrary and odd. That’s because it was arbitrary and odd! It was also an error waiting to happen: in our example –1 worked only because we happened not to have any negative velocities. We knew that “magic constants”, such as –1, are bad for code maintenance (§4.3.1, §2.6.1, §10.11.1, etc.). Here, we see that they can also limit the utility of a function and can be a sign of incomplete thought about the solution; that is, “magic constants” can be – and often are – a sign of sloppy thinking.

Note that this “generic” `high()` can be used for any element type that can be compared using <. For example, we could use `high()` to find the lexicographically last string in a `vector<string>` (see exercise 7).

The `high()` template function can be used for any sequence defined by a pair of iterators. For example, we can exactly replicate our example program:

```
double* get_from_jack(int* count); // jack puts doubles into an array and
// returns the number of elements in *count
vector<double>* get_from_jill(); // jill fills the vector

void fct()
{
    int jack_count = 0;
    double* jack_data = get_from_jack(&jack_count);
    vector<double>* jill_data = get_from_jill();

    double* jack_high = high(jack_data,jack_data+jack_count);
    vector<double>& v = *jill_data;
    double* jill_high = high(&v[0],&v[0]+v.size());
    cout << "jill’s high " << *jill_high << ", jack’s high " << *jack_high;
    // ...

    delete[] jack_data;
    delete jill_data;
}
```

For the two calls here, the Iterator template argument type for `high()` is `double*`. Apart from (finally) getting the code for `high()` correct, there is apparently no difference from our previous solution. To be precise, there is no difference in the code that is executed, but there is a most important difference in the generality of our code. The templated version of `high()` can be used for every kind of sequence that can be described by a pair of iterators. Before looking at the detailed conventions of the STL and the useful standard algorithms that it provides to save us from writing common tricky code, let’s consider a couple of more ways of storing collections of data elements.