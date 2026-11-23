```
for (size_t i { 0 }; i < doubleVector.size(); ++i) {
 print("Enter score {}: ", i + 1);
 cin >> doubleVector[i];
 if (doubleVector[i] > max) {
 max = doubleVector[i];
 }
}
```

```
max /= 100.0;
for (auto element : doubleVector) {
 element /= max;
 print("{} ", element);
}
```

As you can see from this example, you can use a vector just as you would use a standard C-style array. Note that the first for loop uses the size() member function to determine the number of elements in the container. This example also demonstrates the use of a range-based for loop with a vector. Here, the range-based for loop uses auto and not auto& because a reference is required so that the actual elements can be modified in each iteration.

> NOTE operator[] on a vector normally returns a reference to the element, which can be used on the left-hand side of assignment statements. If operator[] is called on a const vector object, it returns a reference to a const element, which cannot be used as the target of an assignment. See Chapter 15, “Overloading C++ Operators,” for details on how this trick is implemented.

# Dynamic-Length vectors

The real power of a vector lies in its ability to grow dynamically. For example, consider the test score normalization program from the previous section with the additional requirement that it should handle any number of test scores. Here is the new version:

```
vector<double> doubleVector; // Create a vector with zero elements.

// Initialize max to smallest number:
double max { -numeric_limits<double>::infinity() };

for (size_t i { 1 }; true; ++i) {
 double value;
 print("Enter score {} (-1 to stop): ", i);
 cin >> value;
 if (value == -1) {
 break;
 }
 doubleVector.push_back(value);
 if (value > max) {
 max = value;
 }
}
```