of elements that are in [b:e) or [b2:e2)
but not in both
p=set_symmetric_difference(b,e,b2,e2,out,f)
Construct a sorted sequence [out:p)
of elements that are in [b:e) or [b2:e2)
but not in both, using f for comparison
For example:

# 948 STL Algorithms

# Chapter 32

```
string s1 = "qwertyasdfgzxcvb";
string s2 = "poiuyasdfg/,mnb";
sort(s1.begin(),s1.end());
// the set algorithms require sorted sequences
sort(s2.begin(),s2.end());
string s3(s1.size()+s2.size e0, ' *'); // set aside enough space for the largest
possible result cout << s3 << '\n';
auto up = set_union(s1.begin(),s1.end(),s2.begin(),s2.end(),s3.begin());
cout << s3 << '\n';
for (auto p = s3.begin(); p!=up; ++p)
cout << *p;
cout << '\n';
```