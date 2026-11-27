The first three arguments are very much the same as those for the LOOKUP function. The remaining arguments require some explanation:

# if_not_found

When a match for the lookup value is not found in the lookup range, this argument can be a text string, e.g., “not found,” that will be returned instead of #N/A.

# match_type

+   0: Exact match is required. This is the default if match type is left out.

+   -1: Exact match or, if none is found, the next smaller item is returned.

+   1: Exact match or, if none is found, the next larger item is returned.

+   2: Allows for a wildcard match using *, ?, and ~ -

+   *: Allows any number of characters.

+   ?: Allows any single character.

+   ~: Used before *, ?, or ~ to allow those characters in the lookup value.

# search_mode

+   1: Search starting with the first item. This is the default.

+   -1: Reverse search starting with the last item.

+   2: Use a binary search method. The lookup range must be in ascending order.

+   -2: Use a binary search method. The lookup range must be in descending order.

The XLOOKUP function can perform on either a column or row basis. We will present an interesting example using the table in Figure 4.33. This is presented in Figure 4.37. There is one XLOOKUP function imbedded in another. The inner

![](bbox=[0.13, 0.6, 0.87, 0.88])

FIGURE 4.37 Carrying out a two-way table lookup using an imbedded XLOOKUP function.