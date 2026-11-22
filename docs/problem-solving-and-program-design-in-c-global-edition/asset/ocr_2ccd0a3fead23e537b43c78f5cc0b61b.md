# Arrays as Input Arguments

ANSI C provides a qualifier that we can include in the declaration of the array formal parameter in order to notify the C compiler that the array is only an input to the function and that the function does not intend to modify the array. The qualifier const allows the compiler to mark as an error any attempt to change an array element within the function.

EXAMPLE 7.8 Function get_max in Fig. 7.6 can be called to find the largest value in an array. It uses the variable list as an array input parameter. If x is a five-element array of type int values, the statement x_large = get_max(x, 5); causes function get_max to search array x for its largest element; this value is returned and stored in x_large. As in the call to function fill_array shown in Fig. 7.5, formal parameter list actually contains the address of the type int variable x[0].

# FIGURE 7.6 Function to Find the Largest Element in an Array

```
1. /*
2. * Returns the largest of the first n values in array list
3. * Pre: First n elements of array list are defined and n > 0
4. */
5. int
6. get_max(const int list[], /* input – list of n integers */
7. int n) /* input – number of list elements to examine */
8. {
9. int i,
10. cur_large; /* largest value so far */
11. /* Initial array element is largest so far. */
12. cur_large = list[0];
13. /* Compare each remaining list element to the largest so far;
14. save the larger */
15. for (i = 1; i < n; ++i)
16. if (list[i] > cur_large)
17. cur_large = list[i];
21. return (cur_large);
22. }
```