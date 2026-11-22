# FIGURE 12.4 (continued)

```
40. * Fills a type planet_t structure with input data. Integer returned as
41. * function result is success/failure/EOF indicator.
42. *
43. * 1 => successful input of planet
44. * 0 => error encountered
45. * EOF => insufficient data before end of file
46. *
47. * In case of error or EOF, value of type planet_t output argument is
48. * undefined.
49. */
50. int
51. scan_planet(planet_t *plnp) /* output - address of planet_t structure to
52. fill */
53. {
54. int result;
55.
56. result = scanf("%s%lf%d%lf%lf", plnp->name,
57. &plnp->diameter,
58. &plnp->moons,
59. &plnp->orbit_time,
60. &plnp->rotation_time);
61.
62. if (result == 5)
63. result = 1;
64. else if (result == EOF)
65. result = 0;
66.
67. return (result);
68. }
```

C3 Compile the implementation file. This step must be repeated any time either the header file or the implementation file is revised.

# Use

U1 Include the library's header file in the user program through an #include directive.

U2 After compiling the user program, include both its object file and the object file created in C3 in the command that activates the linker.

# EXERCISES FOR SECTION 12.3

# Self-Check

+   1. Why do we openly define the constant macro PLANET_STRSIZ in the header file "planet.h" rather than protecting this name as one of the implementation details?