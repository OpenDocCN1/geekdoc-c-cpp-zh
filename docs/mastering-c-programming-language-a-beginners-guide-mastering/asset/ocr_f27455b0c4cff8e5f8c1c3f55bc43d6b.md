that can be used in all situations. We'll show you how to provide a function as a parameter to a separate calling function. The general-purpose algorithms std::transform() and std::accumulate() have been used in numerous examples throughout this book, such as creating string utilities to produce uppercase or lowercase copies of a string or summing the values of a range. These are essentially higher-order function implementations that map and fold. A higher-order function takes one or more other functions as parameters and uses them to produce a new collection of data or a value from a set of data (a list, vector, map, tree, and so on). We'll explore how to use C++ standard containers to implement map and fold methods in this recipe.

# Syntax:

```
return_type func_name(func<return_type func_name(arg_list), other function args)
```

Function name accepts a function named fun name as an argument in the example above. Additional parameters can be sent to both function name and fun name.

# Example:

```
#include <bits/stdc++.h>
using namespace std;

// The function that will be provided
to the calling function as an argument
bool Parser(string y)
{
```