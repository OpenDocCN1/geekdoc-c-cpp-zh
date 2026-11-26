
18:     fill_n(numsInVec.begin() + 3, 3, -9);
19:
20:     cout << "Contents of the vector are: " << endl;
21:     for(size_t index = 0; index < numsInVec.size(); ++ index)
22:     {
23:         cout << "Element [" << index << "] = ";
24:         cout << numsInVec[index] << endl;
25:     }
26:
27:     return 0;
28: }
```

### Output

Contents of the vector are:
Element [0] = 9
Element [1] = 9
Element [2] = 9
Element [3] = -9
Element [4] = -9
Element [5] = -9

### Analysis

Listing 23.4 uses the fill() and fill_n() functions to initialize the contents of the container to two separate sets of values, as shown in Lines 12 and 18. Note the use of the resize() function in Line 15. You use it to create space for a total of six elements. The three new elements are later filled with the value -9, using fill_n() in Line 18. The fill() algorithm works on a complete range, whereas fill_n() can also work on a partial range.

### Tip

You might have noticed that code in Listings 23.1, 23.2, and 23.3 uses constant versions of the iterators; that is, cbegin() and cend(), are used in defining the bounds of elements accessed in a container. However, Listing 23.4 deviates by using begin() and end(). This is simply because the purpose of the algorithm fill() is to modify the elements in the container, and this cannot be achieved using constant iterators that don't allow changes to the element they point to.

Using constant iterators is a good practice, but you can deviate from it when you need to modify the elements they point to.

## Using std::generate() to Initialize Elements to a Value Generated at Runtime

Just as the fill() and fill_n() functions fill a collection with specific values, STL algorithms, such as generate() and generate_n(), are used to initialize collections using values returned by a unary function.

You can use generate() to fill a range using the return value of a generator function:

```
generate(numsInVec.begin(), numsInVec.end(), // range
    rand); // generator function returns random values
```

generate_n() is similar to generate() except that you supply the number of elements to be assigned instead of the closing bound of a range:

```
generate_n(numsInList.begin(), 5, rand);
```

Thus, you can use these two algorithms to initialize the contents of a container to the contents of a file, for example, or to random values, as shown in Listing 23.5.

### Input

### Listing 23.5 Using generate() and generate_n() to Initialize Collections to Random Values

```
0: #include <algorithm>
1: #include <vector>
2: #include <list>
3: #include <iostream>
4: #include <ctime>
5:
6: int main()
7: {
8:     using namespace std;
9:     srand(static_cast<int>(time(NULL))); // seed random generator
10:
11:     vector<int> numsInVec(5);
12:     generate(numsInVec.begin(), numsInVec.end(), // range
13:         rand); // generator function
14:
15:     cout << "Elements in the vector are: ";
16:     for(size_t index = 0; index < numsInVec.size(); ++ index)
17:         cout << numsInVec[index] << " ";
18:     cout << endl;
19:
20:     list<int> numsInList(5);
21:     generate_n(numsInList.begin(), 3, rand);
22:
23: cout << "Elements in the list are: ";
24: for(auto element = numsInList.begin();
25:     element != numsInList.end();
26:     ++ element)
27:     cout << *element << ' ';
28:
29: return 0;
30: }
```

### Output

Elements in the vector are: 41 18467 6334 26500 19169
Elements in the list are: 15724 11478 29358 0 0

### Analysis

The use of a random number generator seeded using the current time in Line 9 means that the output is likely to be different on every run of the application. Listing 23.5 uses generate() in Line 12 to populate all elements in the vector and uses generate_n() in Line 21 to populate the first three elements in the list with random values supplied by the generator function rand(). Note that the generate() function accepts a range as an input and then calls the specified function object rand() for every element in the range. generate_n(), in comparison, accepts only the starting position. It then invokes the specified function object, rand(), the number of times specified by the count parameter to overwrite the contents of that many elements. The elements in the container that are beyond the specified offset are left untouched.

## Processing Elements in a Range by Using for_each()

The for_each() algorithm applies a specified unary function object to every element in the supplied range. The usage of for_each() is

```
fnObjType retValue = for_each(start_of_range,
end_of_range,
unaryFunctionObject);
```

This unary function object can also be a lambda expression that accepts one parameter.

The return value indicates that for_each() returns the function object (or functor) used to process every element in the supplied range. The implication of this specification is that using a struct or a class as a function object can help in storing state information, which you can later query when for_each() is done. This is demonstrated in Listing 23.6, which uses the function object to display elements in a range and also uses it to count the number of elements displayed.

### Input

### Listing 23.6 Displaying the Contents of Sequences by Using for_each()

```
0: #include <algorithm>
1: #include <iostream>
2: #include <vector>
3: #include <string>
4: using namespace std;
5:
6: template <typename elementType>
7: struct DisplayElementKeepcount
8: {
9:   int count;
10:   DisplayElementKeepcount() : count(0) {}
11:
12:   void operator()(const elementType& element)
13:   {
14:     ++ count;
15:     cout << element << ' ';
16:   }
17: };
18:
19: int main()
20: {
21:   vector<int> numsInVec{ 2017, 0, -1, 42, 10101, 25 };
22:
23:   cout << "Elements in vector are: " << endl;
24:   DisplayElementKeepcount<int> functor =
25:     for_each(numsInVec.cbegin(), // Start of range
26:              numsInVec.cend(),   // End of range
27:              DisplayElementKeepcount<int>()); // functor
28:   cout << endl;
29:
30:   // Use the state stored in the return value of for_each!
31:   cout << "" << functor.count << " elements displayed" << endl;
32:
33:   string str("for_each and strings!");
34:   cout << "Sample string: " << str << endl;
35:
36:   cout << "Characters displayed using lambda: " << endl;
37:   int numElements = 0;
38:   for_each(str.cbegin(),
39:            str.cend(),
40:            [&numElements](auto c) { cout << c << ' '; ++numElements; }
41:   );
42:   cout << endl;
43:   cout << "" << numElements << " characters displayed" << endl;
44:
45: return 0;
46: }
```

### Output

Elements in vector are:
2017 0 -1 42 10101 25
6 elements displayed
Sample string: for_each and strings!
Characters displayed using lambda:
for__each__and__strings!
21 characters displayed

### Analysis

This example demonstrates the utility of `for_each()` invoked in Lines 25 and 38, and the function object functor returned by `for_each()` that is programmed to hold the number of times it was invoked in the member variable `count`.

The code features two sample ranges: one contained in a vector of integers, `numsInVec`, and the other a `std::string` object `str`. The first call to `for_each()` uses `DisplayElementKeepCount` as the unary predicate, and the second uses a lambda expression. `for_each()` invokes `operator()` for every element in the supplied range, which in turn prints the element on the screen and increments an internal counter. The function object is returned when `for_each()` is done, and the member `count` determines the number of times the object was used. This facility of storing information (or state) in the object that is returned by the algorithm can be useful in practical programming situations. `for_each()` in Line 38 does exactly the same as its previous counterpart in Line 25 for `std::string`, using a lambda expression instead of a function object. Note that the lambda equivalent being used for type `char` in Line 38 is generic enough that you can use it in its current form in Line 25 for type `int`, too (with minor modifications to the code around).

## Performing Transformations on a Range by Using std::transform()

`std::for_each()` and `std::transform()` are similar in that they both invoke a function object for every element in a source range. However, `std::transform()` has two versions. The first version accepts a unary function and is popularly used to convert a string to upper- or lowercase, using the functions `toupper()` or `tolower()`:

```
string str("THIS is A TEST string!");
transform(str.begin(), // start source range
str.end(), // end source range
strLowerCaseCopy.begin(), // start destination range
::tolower); // unary function
```

The second version accepts a binary function that allows `transform()` to process a pair of elements taken from two different ranges:
