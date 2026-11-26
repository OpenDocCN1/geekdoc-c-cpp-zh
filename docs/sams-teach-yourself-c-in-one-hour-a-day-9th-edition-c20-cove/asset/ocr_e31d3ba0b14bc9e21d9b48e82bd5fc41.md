```
std::multimap<string, string> mapNamesToNumbers;
```

+   2. An associative container that allows duplicate entries. For example:

```
struct FPredicate
{
    bool operator<(const WordProperty& lsh, const WordProperty& rsh) const
    {
        return (lsh.word < rsh.word);
    }
};
```

+   3. Take a hint from the similarly solved Exercise 3 in Lesson 19, “STL set and multiset.”

# Answers for Lesson 21

# Quiz

+   1. A unary predicate.

+   2. It can display data, count elements, or return a value computed using supplied input. See the use of std::transform() in Listing 21.7 with the function tolower(), which returns the lowercase equivalent of a supplied character.

+   3. All entities that exist during the runtime of an application are objects. In this case, even structures and classes can be made to work as functions—hence the term function objects. Note that functions can also be available via function pointers, which are function objects, too.

# Exercises

+   1. A solution is

```
#include<vector>
#include<iostream>
#include<algorithm>
using namespace std;

template <typename elementType = int>
struct Double
{
    void operator()(const elementType element) const
    {
        cout << element * 2 << ' ';
    }
};
```