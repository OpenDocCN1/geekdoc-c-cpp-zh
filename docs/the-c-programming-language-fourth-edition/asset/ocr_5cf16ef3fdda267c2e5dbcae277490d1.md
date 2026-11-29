```
```cpp
if (regex_search(line ,matches,pat)) // search for pat in line
    cout << lineno << ": " << matches[0] << "\n";
}
```
```

The regex_search(line ,matches,pat) searches the line for anything that matches the regular expression stored in pat and if it finds any matches, it stores them in matches. If no match was found, regex_search(line ,matches,pat) returns false. The matches variable is of type smatch. The “s” stands for “sub” and an smatch is a vector of sub-matches. The first element, here matches[0], is the complete match.

For a more complete description see Chapter 37.

# ## 5.6 Math

C++ wasn’t designed primarily with numerical computation in mind. However, C++ is heavily used for numerical computation and the standard library reflects that.

# ## 5.6.1 Mathematical Functions and Algorithms

ptg10564057

In <cmath>, we find the “usual mathematical functions,” such as sqrt(), log(), and sin() for arguments of type float, double, and long double (§40.3). Complex number versions of these functions are found in <complex> (§40.4).

In <numeric>, we find a small set of generalized numerical algorithms, such as accumulate(). For example:

```
```cpp
void f()
{
```
```