# # Chapter 10
# New STL elements

In this chapter, we look at how C++20 brings us various smaller library improvements. We will see reliable ways to convert a type bitwise into another without changing the underlying bit representation; a modern way to retrieve source location information instead of the old way most of us are used from __FUNCTION__ and __LINE__; is a nice improvement to containers when we want to know whether a key exists; and additions to std::string finally allow us to check whether a string begins or ends with another string.

# ## 10.1 bit_cast: Reinterpreting your objects

When we work with low-level code, we come across a need to cast a type bitwise to another type, without changing the underlying bit representation. One example is the serialization of network data, where the data comes in as a byte-stream, and we need to convert the data back to an object, or vice versa. We sometimes also need to cast from one type to another. Showing the bit representation of a float is one example. There, we cast a float to an int to show the underlying representation. The following listing shows the options we had before C++20:

```
float pi = 3.14f;
```