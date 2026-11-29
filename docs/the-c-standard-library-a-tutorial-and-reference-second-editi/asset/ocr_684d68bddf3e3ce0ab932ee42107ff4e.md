```
void fp(const P&);

fp({47,11});       // OK, implicit conversion of {47,11} into P
fp({47,11,3});      // ERROR due to explicit
fp(P{47,11});       // OK, explicit conversion of {47,11} into P
fp(P{47,11,3});     // OK, explicit conversion of {47,11,3} into P
```

In the same manner, an explicit constructor taking an initializer list disables implicit conversions for initializer lists with zero, one, or more initial values.

# 3.1.4 Range-Based for Loops

C++11 introduces a new form of for loop, which iterates over all elements of a given range, array, or collection. It’s what in other programming languages would be called a*foreach* loop. The general syntax is as follows:

```
for ( decl : coll ) {
        statement
}
```

where *decl* is the declaration of each element of the passed collection *coll* and for which the statements specified are called. For example, the following calls for each value of the passed initializer list the specified statement, which writes it on a line to the standard output *cout*:

```
for ( int i : { 2, 3, 5, 7, 9, 13, 17, 19 } ) {
        std::cout << i << std::endl;
}
```

To multiply each element *elem* of a vector *vec* by 3 you can program as follows:

```
std::vector<double> vec;
...
for ( auto& elem : vec ) {
        elem *= 3;
}
```

Here, declaring *elem* as a reference is important because otherwise the statements in the body of the *for* loop act on a local copy of the elements in the vector (which sometimes also might be useful). This means that to avoid calling the copy constructor and the destructor for each element, you should usually declare the current element to be a constant reference. Thus, a generic function to print all elements of a collection should be implemented as follows: