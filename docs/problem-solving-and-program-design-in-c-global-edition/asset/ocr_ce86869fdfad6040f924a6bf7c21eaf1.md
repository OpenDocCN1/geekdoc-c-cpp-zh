# FIGURE 10.12 (continued)

```
FILE * inp;
unit_t data;
int i, status;
/* Gets database of units from file */
inp = fopen("units.txt", "r");
i = 0;
for (status = fscan_unit(inp, &data);
     status == 1 && i < unit_max;
     status = fscan_unit(inp, &data)) {
    units[i++] = data;
}
fclose(inp);
/* Issue error message on premature exit */
if (status == 0) {
    printf("\n*** Error in data format ***\n");
    fprintf("*** Using first %d data values ***\n", i);
} else if (status == EOF) {
    printf("\n*** Error: too much data in file ***\n");
    printf("*** Using first %d data values ***\n", i);
}
/* Send back size of used portion of array */
*unit_size = i;
}
/* Searches for target key in name and abbrev components of first n
* elements of array units
* Returns index of structure containing target or NOT_FOUND
*/
int
search(const unit_t units[], /* array of unit_t structures to search */
     const char *target, /* key searched for in name and abbrev
     components */
    int n) /* number of array elements to search */
{
```