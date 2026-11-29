For example, you can use this header file to print the internal layout of an unordered set:

```
```cpp
// cont/unorderedset1.cpp
#include <unordered_set>
#include <iostream>
#include "buckets.hpp"

int main()
{
    // create and initialize an unordered set
    std::unordered_set<int> inset = { 1,2,3,5,7,11,13,17,19 };
    printHashTableState(inset);

    // insert some additional values (might cause rehashing)
    inset.insert({-7,17,33,4});
    printHashTableState(inset);
}
```
```

Comparing first and second call of printHashTableState(), the program might have the following output (details depend on the concrete platform layout and rehashing strategy of the standard library used):

| | |
|---|---|
| size: 9 | size: 12 |
| buckets: 11 | buckets: 23 |
| load factor: 0.818182 | load factor: 0.521739 |
| max load factor: 1 | max load factor: 1 |
| chaining style: singly-linked | chaining style: singly-linked |
| data: | data: |
| b[0]: 11 | b[0]: |
| b[1]: 1 | b[1]: 1 |
| b[2]: 13 2 | b[2]: 2 |
| b[3]: 3 | b[3]: 3 |
| b[4]: | b[4]: 4 |
| b[5]: 5 | b[5]: 5 -7 |
| b[6]: 17 | b[6]: |
| b[7]: 7 | b[7]: 7 |
| b[8]: 19 | b[8]: |
| b[9]: | b[9]: |
| b[10]: | b[10]: 33 |
| | b[11]: 11 |
| | b[12]: |
| | b[13]: 13 |
| | b[14]: |
| | b[15]: |
| | b[16]: |
| | b[17]: 17 |
| | b[18]: |
| | b[19]: 19 |
| | b[21]: |
| | b[22]: |