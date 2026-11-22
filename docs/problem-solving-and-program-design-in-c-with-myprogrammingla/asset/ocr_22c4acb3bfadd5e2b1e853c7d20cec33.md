# FIGURE 9.20 (continued)

```
/*
* Determines if string value of set represents a valid set (no duplicate
* elements)
*/
int
is_set (const char *set)
{
    int ans;
    if (is_empty(set))
        ans = TRUE;
    else if (is_element(set[0], &set[1]))
        ans = FALSE;
    else
        ans = is_set(&set[1]);
    return (ans);
}
/*
* Determines if value of sub is a subset of value of set.
*/
int
is_subset(const char *sub, const char *set)
{
    int ans;
    if (is_empty(sub))
        ans = TRUE;
    else if (is_element(sub[0], set))
        ans = FALSE;
    else
        ans = is_subset(&sub[1], set);
    return (ans);
}
/*
* Finds the union of set1 and set2.
```