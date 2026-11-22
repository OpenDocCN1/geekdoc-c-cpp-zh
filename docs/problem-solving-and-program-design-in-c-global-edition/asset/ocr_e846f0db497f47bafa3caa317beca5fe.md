# STEP 1 REFINEMENT

We will introduce three new variables to use in our refinement—a counter, ct, to keep track of our position in the heating degree days file, an integer variable to record file status, and an integer variable next_hdd to hold each heating degree days value in turn.

# Additional Program Variables

```
ct        /* position in file */
status    /* input status */
next_hdd  /* one heating degree days value */
```

+   1.1 Scan first value from heating degree days file into heat_deg_days, and initialize coldest_mon to 1.
+   1.2 Initialize ct to 2.
+   1.3 Scan a value from the file into next_hdd, saving status.
+   1.4 For as long as no faulty data or not at end of file, repeat
+       1.5 if next_hdd is greater than heat_deg_days
+           1.6 Copy next_hdd into heat_deg_days.
+           1.7 Copy ct into coldest_mon.
+       1.8 Increment ct.
+       1.9 Scan a value from the file into next_hdd, saving status.

# STEP 4 REFINEMENT

+   4.1 Calculate heat_loss as the product of heating_req, floor_space, and heat_deg_days.
+   4.2 Calculate energy_resrc as the product of efficiency (converted to hundredths), solar_insol, and the number of days in the coldest month.
+   4.3 Calculate collect_area as heat_loss divided by energy_resrc. Round result to nearest whole square foot.

We will develop a separate function for finding the number of days in a month, a value needed in step 4.2 (see Fig. 6.12).

# Functions

Functions nth_item and days_in_month are quite simple, so we will show only their implementation. Figure 6.13 is an implementation of the entire program for approximating the necessary size of a solar collecting area for solar heating a certain structure in a given geographic area.

# Input file hdd.txt

```
995 900 750 400 180 20 10 10 60 290 610 1051
```

# Input file solar.txt

```
500 750 1100 1490 1900 2100 2050 1550 1200 900 500 500
```