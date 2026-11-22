# FIGURE 10.2 Function with a Structured Input Parameter

```
/* 
 * Displays with labels all components of a planet_t structure 
 */
void print_planet(planet_t pl) /* input – one planet structure */
{
    printf("%s\n", pl.name);
    printf(" Equatorial diameter: %.0f km\n", pl.diameter);
    printf(" Number of moons: %d\n", pl.moons);
    printf(" Time to complete one orbit of the sun: %.2f years\n",
           pl.orbit_time);
    printf(" Time to complete one rotation on axis: %.4f hours\n",
           pl.rotation_time);
}
```

Having an output function like print_planet helps us to view the planet object as a concept at a higher level of abstraction rather than as an ad hoc collection of components.

Another function that would help us think of a planet as a data object is a function that would perform an equality comparison of two planets. Although C permits copying of a structure using the assignment operator, the equality and inequality operators cannot be applied to a structured type as a unit. Figure 10.3 shows a planet_equal function that takes two planets as input arguments and returns 1 or 0 depending on whether all components match.

# FIGURE 10.3 Function Comparing Two Structured Values for Equality

```
#include <string.h>
/*
 * Determines whether or not the components of planet_1 and planet_2 match
 */
int
planet_equal(planet_t planet_1, /* input – planets to
                                           compare */
             planet_t planet_2) /* */
{
```