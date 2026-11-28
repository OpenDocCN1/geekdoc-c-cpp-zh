follows: Instead of searching for both values in the whole source range, you should try to find out, while searching for them, which value comes first. For example:

```
pos25 = find (coll.begin(), coll.end(), // range
              25);                      // value
pos35 = find (coll.begin(), pos25,      // range
              35);                      // value

if (pos25 != coll.end() && pos35 != pos25) {
    // pos35 is in front of pos25
    // so, only [pos35,pos25) is valid
    ...
}
else {
    pos35 = find (pos25, coll.end(),    // range
                  35);                  // value
    if (pos35 != coll.end()) {
        // pos25 is in front of pos35
        // so, only [pos25,pos35) is valid
        ...
    }
    else { // 25 and/or 35 not found
        ...
    }
}
```

In contrast to the previous version, you don't search for 35 in the full range of all elements of coll. Instead, you first search for it from the beginning to pos25. Then, if it's not found, you search for it in the part that contains the remaining elements after pos25. As a result, you know which iterator position comes first and which subrange is valid.

This implementation is not very efficient. A more efficient way to find the first element that has either value 25 or value 35 is to search exactly for that. You could do this by using find_if() and passing a lambda (see Section 3.1.10, page 28), defining the criterion that is evaluated with each element in coll:

```
pos = find_if (coll.begin(), coll.end(), // range
               [](int i) {               // criterion
                   return i == 25 || i == 35;
               });

if (pos == coll.end()) {
    // no element with value 25 or 35 found
    ...
}
else if (*pos == 25) {
```