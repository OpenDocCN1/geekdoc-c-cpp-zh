# FIGURE 8.14 (continued)

```
/* Fills array of pointers and sorts */
for (i = 0; i < num_app; ++i)
alpha[i] = applicants[i]; /* copies ONLY address */
select_sort_str(alpha, num_app);

/* Displays both lists */
printf("\n\n%s=30s%c=30s\n\n", "Application Order", '',
'Alphabetical Order");
for (i = 0; i < num_app; ++i)
printf("%-30s%c%-30s\n", applicants[i], '', alpha[i]);

return(0);
}
/*
Finds the index of the string that comes first alphabetically in
elements min_sub..max_sub of list
Pre: list[min_sub] through list[max_sub] are of uniform case;
max_sub >= min_sub
*/
int
alpha_first(char *list[], /* input - array of pointers to strings */
int min_sub, /* input - minimum and maximum subscripts */
int max_sub) /* of portion of list to consider */
{
int first, i;

first = min_sub;
for (i = min_sub + 1; i <= max_sub; ++i)
if (strcmp(list[i], list[first]) < 0)
first = i;

return (first);
}
/*
Orders the pointers in array list so they access strings
in alphabetical order
Pre: first n elements of list reference strings of uniform case;
n > 0
*/
void
```