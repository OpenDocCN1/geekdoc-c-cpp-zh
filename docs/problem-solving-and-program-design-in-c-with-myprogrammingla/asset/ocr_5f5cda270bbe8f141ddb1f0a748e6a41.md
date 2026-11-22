# FIGURE 10.12 (continued)

```
int i,
found = 0, /* whether or not target has been found */
where; /* index where target found or NOT_FOUND */
/* Compare name and abbrev components of each element to target */
i = 0;
while ((found && i < n) {
if (strcmp(units[i].name, target) == 0 ||
strcmp(units[i].abbrev, target) == 0)
found = i;
else
++i;
}
/* Return index of element containing target or NOT_FOUND */
if (found)
where = i;
else
where = NOT_FOUND;
return (where);
}
```

Converts one measurement to another given the representation of both
in a standard unit. For example, to convert 24 feet to yards given a
standard unit of inches: quantity = 24, old_stand = 12 (there are 12
inches in a foot), new_stand = 36 (there are 36 inches in a yard),
result is 24 * 12 / 36 which equals 8

```
double
convert(double quantity, /* value to convert */
double old_stand, /* number of standard units in one of
quantity's original units */
double new_stand) /* number of standard units in 1 new unit */
{
return (quantity * old_stand / new_stand);
}
```