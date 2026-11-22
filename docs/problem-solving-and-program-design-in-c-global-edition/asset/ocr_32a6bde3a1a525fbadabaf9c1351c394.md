# FIGURE 9.20 (continued)

```
printf("\nEnter two sets to test set_union> ");
get_set(set_one);
get_set(set_two);
printf("\nThe union of ");
print_set(set_one);
printf(" and ");
print_set(set_two);
printf(" is ");
print_set(set_union(set_three, set_one, set_two));
putchar('\n');

return (0);

}

/*
 * Determines if set is empty. If so, returns 1; if not, returns 0.
 */
int
is_empty(const char *set)
{
    return (set[0] == '\0');
}

/*
 * Determines if ele is an element of set.
 */
int
is_element(char ele, /* input - element to look for in set */
           const char *set) /* input - set in which to look for ele */
{
    int ans;

    if (is_empty(set))
        ans = FALSE;
    else if (set[0] == ele)
        ans = TRUE;
    else
        ans = is_element(ele, &set[1]);

    return (ans);
}
```