Given that the values shown have been stored in `resort`, complete the following table to check your understanding of component selection.

```
Variable resort, a structure of type location_t
.place H a w a i \0 ? ? . . .
.longitude 158 0 W
.latitude 21 30 N
```

| Reference | Data Type of Reference | Value |
| :--- | :--- | :--- |
| resort.latitude | long_lat_t | 21 30 'N' |
| resort.place | | |
| resort.longitude.direction | | |
| | int | 30 |
| resort.place[3] | | |

3. A catalog listing for a textbook consists of the authors' names, the title, the publisher, and the year of publication. Declare a structure type `catalog_entry_t` and a variable `book`, and write statements that store the relevant data for this textbook in `book`.

# 10.2 Structure Type Data as Input and Output Parameters

When a structured variable is passed as an input argument to a function, all of its component values are copied into the components of the function's corresponding formal parameter. When such a variable is used as an output argument, the address-of operator must be applied in the same way that we would pass output arguments of the standard types `char`, `int`, and `double`.

# EXAMPLE 10.3

Our observatory program from Example 10.1 and Example 10.2 frequently needs to output as a unit all of the descriptive data about a planet. Figure 10.2 shows a function to do this.

To display the value of our structure `current_planet`, we would use the call statement

```
print_planet(current_planet);
```