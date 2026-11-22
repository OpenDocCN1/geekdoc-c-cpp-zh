# FIGURE 12.4 (continued)

```
 * Fills a type planet_t structure with input data. Integer returned as
 * function result is success/failure/EOF indicator.
 * 1 => successful input of planet
 * 0 => error encountered
 * EOF => insufficient data before end of file
 * In case of error or EOF, value of type planet_t output argument is
 * undefined.
 */
int
scan_planet(planet_t *plnp) /* output - address of planet_t structure to
                             fill */
{
    int result;

    result = scanf("%s%lf%d%lf%lf", plnp->name,
                   &plnp->diameter,
                   &plnp->moons,
                   &plnp->orbit_time,
                   &plnp->rotation_time);

    if (result == 5)
        result = 1;
    else if (result == EOF)
        result = 0;
    return (result);
}
```

C3 Compile the implementation file. This step must be repeated any time either the header file or the implementation file is revised.

# Use

+   U1 Include the library's header file in the user program through an #include directive.

+   U2 After compiling the user program, include both its object file and the object file created in C3 in the command that activates the linker.

# EXERCISES FOR SECTION 12.3

# Self-Check

+   1. Why do we openly define the constant macro PLANET_STRSIZ in the header file "planet.h" rather than protecting this name as one of the implementation details?