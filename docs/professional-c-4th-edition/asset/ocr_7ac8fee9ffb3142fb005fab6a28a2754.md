```
if (iter->empty())
    iter = strings.erase(iter);
else
    ++iter;
}
```

This solution is inefficient and not recommended. The correct solution for this problem is the so-called remove-erase-idiom, which runs in linear time and is explained next.

Algorithms have access only to the iterator abstraction, not to the container. Thus, the remove algorithms cannot really remove them from the underlying container. Instead, the algorithms work by replacing the elements that match the given value or predicate with the next element that does not match the given value or predicate. It does so using move assignments. The result is that the range becomes partitioned into two sets: the elements to be kept and the elements to be erased. An iterator is returned that points to the first element in the range of elements to be erased. If you want to actually erase these elements from the container, you must first use the remove() algorithm, then call erase() on the container to erase all the elements from the returned iterator up to the end of the range. This is the remove-erase-idiom. Here is an example of a function that removes empty strings from a vector of strings:

```
void removeEmptyStrings(vector<string>& strings)
{
    auto it = remove_if(begin(strings), end(strings),
                        [](const string& str) { return str.empty(); });
    // Erase the removed elements
    strings.erase(it, end(strings));
}
```

```
int main()
{
    vector<string> myVector = {"", "one", "", "two", "three", "four"};
    for (auto str : myVector) { cout << "\"" << str << "\"" << " "; }
    cout << endl;
    removeEmptyStrings(myVector);
    for (auto str : myVector) { cout << "\"" << str << "\"" << " "; }
    cout << endl;
    return 0;
}
```

The output is as follows:

"" "one" "" "two" "three" "four"
"one" "two" "three" "four"

> WARNING When using the remove-erase-idiom, make sure not to forget the second argument to erase()! If you forget this second argument, erase() will only erase a single element from the container, that is, the element pointed to by the iterator passed as first argument.