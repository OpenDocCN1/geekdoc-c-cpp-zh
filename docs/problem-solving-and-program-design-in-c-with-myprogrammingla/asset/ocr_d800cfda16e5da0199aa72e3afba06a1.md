# FIGURE 10.12 Universal Measurement Conversion Program Using an Array of Structures

```
1.  /*
2.   * Converts measurements given in one unit to any other unit of the same
3.   * category that is listed in the database file, units.txt.
4.   * Handles both names and abbreviations of units.
5.   */
6.  
7.  #include <stdio.h>
8.  #include <string.h>
9.  
10. #define NAME_LEN    30        /* storage allocated for a unit name    */
11. #define ABBREV_LEN  15        /* storage allocated for a unit abbreviation */
12. #define CLASS_LEN   20        /* storage allocated for a measurement class */
13. #define NOT_FOUND   -1        /* value indicating unit not found    */
14. #define MAX_UNITS   20        /* maximum number of different units handled */
15. 
16. typedef struct {
17.     char    name[NAME_LEN];   /* character string such as "milligrams" */
18.     char    abbrev[ABBREV_LEN];/* shorter character string such as "mg" */
19.     char    class[CLASS_LEN];  /* character string such as "pressure",
20.                                    "distance", "mass"    */
21.     double  standard;         /* number of standard units equivalent
22.                                    to this unit    */
23. } unit_t;
24. 
25. int fscan_unit(FILE *filep, unit_t *unitp);
26. void load_units(int unit_max, unit_t units[], int *unit_sizep);
27. int search(const unit_t units[], const char *target, int n);
28. double convert(double quantity, double old_stand, double new_stand);
29. 
30. int
31. main(void)
32. {
33.     unit_t  units[MAX_UNITS];   /* units classes and conversion factors*/
34.     int     num_units;          /* number of elements of units in use  */
35.     char    old_units[NAME_LEN];/* units to convert (name or abbrev)   */
36.     char    new_units[NAME_LEN];/* units to convert to (name or abbrev)*/
37.     int     status;             /* input status    */
38.     double  quantity;           /* value to convert    */
```