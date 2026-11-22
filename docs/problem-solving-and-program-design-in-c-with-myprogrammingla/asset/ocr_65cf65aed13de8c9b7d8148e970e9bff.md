+   6. if conversion is impossible
+   7. Issue appropriate error message.
+   else
+   8. Compute and display conversion.
+   9. Get value to convert and old and new unit names.

The refinement of step 1 follows.

+   1.1 Open database file.
+   1.2 Initialize subscripting variable i.
+   1.3 Scan a unit structure from the database file.
+   1.4 Repeat until EOF, data format error, or attempted overflow of units list
+       1.4.1 Store unit structure in units array.
+       1.4.2 Update i.
+       1.4.3 Scan next unit structure from file.
+   1.5 Close database file.

We will develop separate functions for step 1 (load_units), for step 1.3 and step 1.4.3 (scan_unit), for the search used in step 4 and step 5, and for the conversion aspect of step 8. We can base our search function on the linear search algorithm used in Fig. 7.14.

# IMPLEMENTATION

Code that implements our universal conversion program is shown in Fig. 10.12. In the universal conversion program, it makes sense to use two sources of input. The database of units is taken from a file (units.txt) that can be created once and then used for many runs of the program. In contrast, the program expects that the conversion problems will be entered interactively.

# TESTING

In addition to testing the conversion of units of liquid volume, distance, and mass using values whose conversions are easy to verify, we should also select test cases that exercise each of the error message facilities of the program. Figure 10.13 shows a small data file and one run of the conversion program. The database in this file assumes standard units of meters, liters, and kilograms. Note that all that is required by the program is that the database consistently use some standard units. It does not prescribe what units these must be.