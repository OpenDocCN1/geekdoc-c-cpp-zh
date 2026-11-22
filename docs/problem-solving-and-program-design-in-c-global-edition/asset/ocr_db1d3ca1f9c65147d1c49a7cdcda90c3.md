# FIGURE 6.13 Program to Approximate Solar Collecting Area Size

```
/*
 * Estimate necessary solar collecting area size for a particular type of
 * construction in a given location.
 */
#include <stdio.h>

int days_in_month( int );
int nth_item(FILE *, int);

int main(void)
{
 int heat_deg_days, /* average for coldest month */
 solar_insol, /* average daily solar radiation per
 ft^2 for coldest month */
 coldest_mon, /* coldest month: number in range 1..12 */
 heating_req, /* BTU / degree day ft^2 requirement for
 given type of construction */
 efficiency, /* % solar insolation converted to
 usable heat */
 collect_area, /* ft^2 needed to provide heat for
 coldest month */
 ct, /* position in file */
 status, /* file status variable */
 next_hdd, /* one heating degree days value */
 double floor_space, /* ft^2 */
 heat_loss, /* BTUs lost in coldest month */
 energy_resrc; /* BTUs heat obtained from 1 ft^2
 collecting area in coldest month */
 FILE *hdd_file; /* average heating degree days for each
 of 12 months */
 FILE *solar_file; /* average solar insolation for each
 of 12 months */

 /* Get average heating degree days for coldest month from file */
 hdd_file = fopen("hdd.txt", "r");
 fscanf(hdd_file, "%d", &heat_deg_days);
 coldest_mon = 1;
 ct = 2;
 status = fscanf(hdd_file, "%d", &next_hdd);
 while (status == 1) {
```