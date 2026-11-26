```
return 0;
}
```

# 2. This is what the lambda would look like:

```
[=](int& element) { element += num; }
```

The working sample that contains it:

```
#include<iostream>
#include<algorithm>
#include<vector>
using namespace std;

int main()
{
    vector<int> vecNumbers(25, -5, 122, 2021, -10001);
    // template lambda that displays element on screen
    auto displayElement = [](typename T>(const T& element)
    { cout << element << " "; };

    cout << "Elements in vector in initial order:\n";
    for_each(vecNumbers.cbegin(), vecNumbers.cend(), displayElement);

    cout << "\nEnter number to add to all elements: ";
    int num = 0;
    cin >> num;

    for_each(vecNumbers.begin(), vecNumbers.end(),
    [=](int& element) { element += num; });

    cout << "\nElements after adding the supplied number:\n";
    for_each(vecNumbers.cbegin(), vecNumbers.cend(), displayElement);

    return 0;
}
```

# Answers for Lesson 23

# Quiz

+   1. Use the `std::list::remove_if()` function because it ensures that existing iterators to elements in the list (that were not removed) remain valid.