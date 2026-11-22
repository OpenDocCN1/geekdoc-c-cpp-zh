# FIGURE 10.3 (continued)

```
10.     return (strcmp(planet_1.name, planet_2.name) == 0 &&
11.         planet_1.diameter == planet_2.diameter &&
12.         planet_1.moons == planet_2.moons &&
13.         planet_1.orbit_time == planet_2.orbit_time &&
14.         planet_1.rotation_time == planet_2.rotation_time);
15. }
```

A planet input function would also help us to process current_planet as planet_t data. Figure 10.4 shows the function scan_planet that resembles scanf in that it takes an output argument and returns the value 1 if its single output argument is successfully filled, returns the value 0 if there is an error, and returns the negative value EOF if the end of the file is encountered.

As you can see from this example, manipulating a structured output argument using operators * and . really requires you to keep C's operator-precedence rules straight. In order to use scanf to store a value in one component of the structure whose address is in plnp, we must carry out the following steps (in order):

+   1. Follow the pointer in plnp to the structure.
+   2. Select the component of interest.
+   3. Unless this component is an array (e.g., component name in Fig. 10.4), get its address to pass to scanf.

When we check our precedence chart (see Table 10.1), we find that this reference

```
&*plnp.diameter
```

would attempt step 2 before step 1. For this reason, the function in Fig. 10.4 overrides the default operator precedence by parenthesizing the application of the indirect referencing (pointer-following) operator, the unary * . Figure 10.5 shows the data areas of functions main and scan_planet during the execution of the following statement in main:

```
status = scan_planet(&current_planet);
```

We are assuming that the assignment statement of scan_planet calling scanf has just finished executing and that it has successfully obtained input values for all components of the output argument structure.

In Table 10.2, we analyze the reference *(&plnp).diameter from our function scan_planet. C also provides a single operator that combines the functions of the indirection and component selection operators. This indirect component selection

Indirect component selection operator the character sequence -> placed between a pointer variable and a component name creates a reference that follows the pointer to a structure and selects the component