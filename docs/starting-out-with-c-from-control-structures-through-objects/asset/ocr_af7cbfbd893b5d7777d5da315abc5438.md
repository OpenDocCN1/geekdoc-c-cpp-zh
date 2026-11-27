Now you are ready to define an actual vector object. The syntax for defining a vector is somewhat different from the syntax used in defining a regular variable or array. Here is an example:

```
vector<int> numbers;
```

This statement defines numbers as a vector of ints. Notice that the data type is enclosed in angled brackets, immediately after the word vector. Because the vector expands in size as you add values to it, there is no need to declare a size. You can define a starting size, if you prefer. Here is an example:

```
vector<int> numbers(10);
```

This statement defines numbers as a vector of 10 ints. This is only a starting size, however. Although the vector has 10 elements, its size will expand if you add more than 10 values to it.

> NOTE: If you specify a starting size for a vector, the size declarator is enclosed in parentheses, not square brackets.

When you specify a starting size for a vector, you may also specify an initialization value. The initialization value is copied to each element. Here is an example:

```
vector<int> numbers(10, 2);
```

In this statement, numbers is defined as a vector of 10 ints. Each element in numbers is initialized to the value 2.

You may also initialize a vector with the values in another vector. For example, look at the following statement. Assume that set1 is a vector of ints that already has values stored in it.

```
vector<int> set2(set1);
```

After this statement executes, set2 will be a copy of set1.

Table 7-3 summarizes the vector definition procedures we have discussed.

| Definition Format | Description |
| :--- | :--- |
| `vector<float> amounts;` | Defines amounts as an empty vector of floats. |
| `vector<string> names;` | Defines names as an empty vector of string objects. |
| `vector<int> scores(15);` | Defines scores as a vector of 15 ints. |
| `vector<char> letters(25, 'N');` | Defines letters as a vector of 25 characters. Each element is initialized with 'N'. |
| `vector<double> values2(values1);` | Defines values2 as a vector of doubles. All the elements of values1, which is also a vector of doubles, are copied to value2. |

# Storing and Retrieving Values in a vector

To store a value in an element that already exists in a vector, you may use the array subscript operator []. For example, look at Program 7-21.