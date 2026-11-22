# FIGURE 10.12 (continued)

```
```c
int old_index, /* index of units element where */
new_index; /* index where new_units found */

/* Load units of measurement database */
load_units(MAX_UNITS, units, &num_units);

/* Convert quantities to desired units until data format error
(including error code returned when q is entered to quit) */
printf("Enter a conversion problem or q to quit.\n");
printf("To convert 25 kilometers to miles, you would enter\n");
printf("-> 25 kilometers miles\n");
printf("or, alternatively,\n");
printf("-> 25 km mi> ");

for (status = scanf("%lf%s%s", &quantity, old_units, new_units);
status == 3;
status = scanf("%lf%s%s", &quantity, old_units, new_units)) {
printf("Attempting conversion of %4f %s to %s . . \n",
quantity, old_units, new_units);
old_index = search(units, old_units, num_units);
new_index = search(units, new_units, num_units);
if (old_index == NOT_FOUND)
printf("Unit %s not in database\n", old_units);
else if (new_index == NOT_FOUND)
printf("Unit %s not in database\n", new_units);
else if (strcmp(units[old_index].class,
units[new_index].class) != 0)
printf("Cannot convert %s (%s) to %s (%s)\n",
old_units, units[old_index].class,
new_units, units[new_index].class);
else
printf("%4.4fs = %4.4f %s\n", quantity, old_units,
convert(quantity, units[old_index].standard,
units[new_index].standard),
new_units);
printf("\nEnter a conversion problem or q to quit.\n > ");
}
```
```