When you overload the ++ or -- operators in C++, you have to tell the compiler whether you want to redefine the prefix or suffix form of the operator. The designers of C++ chose to indicate the suffix form by passing an integer argument that has no purpose other than to differentiate it from its prefix counterpart. Thus, to overload the prefix form of the ++ operator for the Direction type, you would define the function

```
```cpp
Direction operator++(Direction & dir) {
    dir = Direction(dir + 1);
    return dir;
}
```
```

To overload the suffix form, you would instead define the function

```
```cpp
Direction operator++(Direction & dir, int) {
    Direction old = dir;
    dir = Direction(dir + 1);
    return old;
}
```
```

Note that the dir parameter must be passed by reference so that the function can change its value. This example also illustrates the fact that C++ doesn't require a parameter name if you aren't going to use that value.

Given that the only purpose in overloading this operator is to enable the standard **for** loop idiom, the library version of the Direction type overrides only the suffix form. This extension is useful for any enumerated type for which it makes sense to iterate through the elements.

Once you have made the extensions described in this section, the Direction type becomes much easier to use. For example, if you execute

```
```cpp
for (Direction dir = NORTH; dir <= WEST; dir++)
    cout << dir << endl;
```
```

you get the following output:

![](bbox=[0.21, 0.7, 0.63, 0.79])

Generating this output without these extensions would be much more difficult.