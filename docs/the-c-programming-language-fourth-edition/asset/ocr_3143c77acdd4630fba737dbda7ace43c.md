```
for (int i=0; i<n; ++i)
```

```
cout << v[i] << ' ';
```

ptg10564057

This produces:

nth: 24

10 8 15 19 21 15 8 7 6 17 21 2 18 8 1 9 3 21 20 18 10 7 3 3 8 11 11 22 22 22 23

The nth_element() differs from partial_sort() in that the elements before n are not necessarily sorted, just all less than the nth element. Replacing nth_element with partial_sort in that example (and using the same seed for the random number generator to get the same sequence), I got: nth: 995

1 2 3 3 3 6 7 7 8 8 8 8 9 10 10 11 11 11 15 15 17 18 18 19 20 21 21 21 22 22 22 23

The nth_element() algorithm is particularly useful for people – such as economists, sociologists, and teachers – who need to look for medians, percentiles, etc.

Sorting C-style strings requires an explicit sorting criterion. The reason is that C-style strings are simply pointers with a set of conventions for their use, so < on pointers compares machine addresses rather than character sequences. For example:

# Section 32.6

# Sorting and Searching

```
vector<string> vs = {"Helsinki","Copenhagen","Oslo","Stockholm"};
vector<char*> vcs = 
{"Helsinki","Copenhagen","Oslo","Stockholm"}; void use()
```