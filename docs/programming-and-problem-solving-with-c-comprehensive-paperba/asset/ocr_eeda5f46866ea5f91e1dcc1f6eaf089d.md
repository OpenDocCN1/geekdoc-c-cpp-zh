![](bbox=[0.15, 0.05, 0.78, 0.45])

In earlier chapters, we saw how the string class allows us to access an individual character within a string:

```
```cpp
string aString;
aString = "Hello";
cout << aString.at(1); // Prints 'e'
```
```

Although string is a class (not an array), the string class was written using the advanced C++ technique of operator overloading to give the [ ] operator another meaning (string component selection) in addition to its standard meaning (array element selection). As a consequence, a string object is similar to an array of characters but has special properties. Thus we can write the last statement in the preceding example in an alternative manner:

```
```cpp
cout << aString[1]; // Also prints 'e'
```
```

Even though C++ supports this alternative syntax, we recommend using the at operation because it checks whether the requested position is within the valid range of positions for the given string. Accessing the string with array index notation doesn't perform this check.

# Out-of-Bounds Array Indexes

Given the declaration

```
```cpp
float alpha[100];
```
```

the valid range of index values is 0 through 99. What happens if we execute the statement

```
```cpp
alpha[1] = 62.4;
```
```