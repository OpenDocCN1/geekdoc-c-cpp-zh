# # Typical Vector Operations

The behavioral specifications and public members of the `std::vector` class are defined by the C++ standard. Consequently, operations on `vector` that you will learn in this lesson are supported by a variety of C++ programming platforms that are standard compliant.

# ## Instantiating a Vector

`vector` is a template class that needs to be instantiated in accordance with template instantiation techniques that are covered in Lesson 14, “An Introduction to Macros and Templates.” The template instantiation of `vector` needs to specify the type of the elements that you intend to collect in a dynamic array:

```
```cpp
std::vector<int> dynIntArray; // vector containing integers
std::vector<float> dynFloatArray; // vector containing floats
std::vector<Tuna> dynTunaArray; // vector containing Tunas
```
```

To declare an iterator that points to an element in the vector, you use

```
```cpp
std::vector<int>::const_iterator elementInVec;
```
```

If you need an iterator that can be used to modify values or invoke non-`const` functions, you use `iterator` instead of `const_iterator`.

The overloaded constructors provided by `std::vector` let you specify the number of elements that the vector should be instantiated with and their initial values. You can even use part of a vector in instantiating another vector.

Listing 17.1 demonstrates a few vector instantiations.

# ### Input

# #### Listing 17.1 Different Ways of Instantiating std::vector: Specifying Size, Specifying the Initial Value, and Copying Values

```
```cpp
0: #include <vector>
1:
2: int main()
3: {
4:   // vector of integers
5:   std::vector<int> integers;
6:
7:   // vector initialized using list initialization
8:   std::vector<int> initVector{ 202, 2017, -1 };
9:
10: // Instantiate a vector with 10 elements(it can still grow)
11: std::vector<int> tenElements(10);
12:
13: // Instantiate a vector with 10 elements, each initialized to 90
```
```