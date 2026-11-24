contents of **occupants[349]** to the sum and increments **counter** to have the value
to 350. At this point, the loop condition is false, and control exits the loop.

Note how we used the named constant **BUILDING_SIZE** in both the array
declaration and the For loop. When constants are used in this manner, changes
are easy to make. If the number of apartments changes from 350 to 400, we need
to change only one line: the **const** declaration of **BUILDING_SIZE**. If we had
used the literal value 350 in place of **BUILDING_SIZE**, we would need to
update several of the statements in our previous code, and probably many more
throughout the rest of the program.

The following is a complete program that uses the **occupants** array. The
program fills the array with occupant data read from an input file and then lets
the user interactively look up the number of occupants in a specific apartment.

![](bbox=[0.121, 0.373, 0.885, 0.663])