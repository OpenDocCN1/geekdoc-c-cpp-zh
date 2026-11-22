```
43. * 0 => error encountered
44. * EOF => insufficient data before end of file
45. *
46. * In case of error or EOF, value of type planet_t output argument is
47. * undefined.
48. */
49. /*
50. extern int
51. scan_planet(planet_t *plnp); /* output - address of planet_t structure to
52. fill */
53. #endif
```

# EXERCISES FOR SECTION 12.6

# Self-Check

+   1. Use conditional compilation to select an appropriate call to printf. Assume that on a UNIX-family operating system, the name UNIX will be defined in the C preprocessor; on a VMS-family operating system, the name VMS will be defined. The desired message on UNIX is Enter <ctrl-d> to quit. The desired message on VMS is Enter <ctrl-z> to quit.

+   2. Consider the header file shown in Fig. 12.11. Describe what happens (a) when the preprocessor first encounters a #include "planet.h" directive and (b) when the preprocessor encounters a second #include "planet.h" directive.

# 12.7 Arguments to Function main

Up to this point, we have always defined function main with a void parameter list. However, as another possibility, we could use the following prototype that indicates that main has two formal parameters: an integer and an array of pointers to strings:

```
int
main(int argc, /* input - argument count (including
program name) */
char *argv[]) /* input - argument vector */
```