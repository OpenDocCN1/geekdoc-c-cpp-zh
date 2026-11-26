```
2: #include <iostream>
3:
4: // unary predicate for * _if functions
5: auto IsEven = [](const auto& number) (return (number % 2) == 0; );
6:
7: int main()
8: {
9: using namespace std;
10: vector<int> numsInVec{ 2017, 0, -1, 42, 10101, 25 };
11:
12: size_t numZeroes = count(numsInVec.cbegin(), numsInVec.cend(), 0);
13: cout << "Number of instances of '0': " << numZeroes << endl;
14:
15: size_t numEvenNums = count_if(numsInVec.cbegin(),
16: numsInVec.cend(), IsEven);
17:
18: cout << "Number of even elements: " << numEvenNums << endl;
19: cout << "Number of odd elements: ";
20: cout << numsInVec.size() - numEvenNums << endl;
21:
22: return 0;
23: }
```

# Output

Number of instances of '0': 1
Number of even elements: 2
Number of odd elements: 4

# Analysis

Line 12 uses count() to determine the number of instances of 0 in the vector. Similarly, Line 15 uses count_if() to determine the number of even elements in the vector. It uses the predicate IsEven that is implemented as a lambda expression in Line 5. Note the third parameter, which is a unary predicate IsEven(), defined in Lines 5 through 9. The number of elements in the vector that are odd is calculated by subtracting the return of count_if() from the total number of elements contained in the vector returned by size().

# Searching for an Element or a Range in a Collection

Listing 23.1 demonstrates how you can find an element in a container. Sometimes, you need to find a range of values or a pattern. In such situations, you should use search() or search_n(). search() can be used to check if one range is contained in another:

```
auto range = search(numsInVec.cbegin(), // Start range to search in
numsInVec.cend(), // End range to search in
```