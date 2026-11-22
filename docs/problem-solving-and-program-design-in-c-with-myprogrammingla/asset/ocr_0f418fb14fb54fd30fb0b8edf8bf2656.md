# DATA REQUIREMENTS

# Structured Data Type

```
unit_t
components:
    name    /** character string such as "milligrams" */
    abbrev  /** shorter character string such as "mg" */
    class   /** character string "liquid_volume",
             "distance", or "mass" */
    standard /** number of standard units that are
              equivalent to this unit */
```

# Problem Constants

| NAME_LEN | 30 | storage allocated for a unit name |
| ABBREV_LEN | 15 | storage allocated for a unit abbreviation |
| CLASS_LEN | 20 | storage allocated for a measurement class |
| MAX_UNITS | 20 | maximum number of different units handled |

# Problem Inputs

```
unit_t units[MAX_UNITS] /* array representing unit conversion factors database */
double quantity         /* value to convert */
char old_units[NAME_LEN] /* name or abbreviation of units to be converted */
char new_units[NAME_LEN] /* name or abbreviation of units to convert to */
```

# Problem Output

Message giving conversion.

# DESIGN

# ALGORITHM

+   1. Load units of measurement database.
+   2. Get value to convert and old and new unit names.
+   3. Repeat until data format error encountered.
+      4. Search for old units in database.
+      5. Search for new units in database.