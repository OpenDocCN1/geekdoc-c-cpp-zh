the rules for DNA dictate that this strand can bind to the longer one only at position 1:

![](bbox=[0.39, 0.17, 0.81, 0.24])

By contrast, the strand

![](bbox=[0.55, 0.29, 0.66, 0.31])

matches at either position 2 or position 7.

Write a function

```
int findDNAMatch(string s1, string s2, int start = 0);
```

that returns the first position at which the DNA strand s1 can attach to the strand s2. As in the find method for the string class, the optional start parameter indicates the index position at which the search should start. If there is no match, findDNAMatch should return -1.