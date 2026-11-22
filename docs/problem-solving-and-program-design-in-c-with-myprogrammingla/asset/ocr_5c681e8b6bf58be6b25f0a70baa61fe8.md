# FIGURE 5.9 Program to Monitor Gasoline Storage Tank

```
/*
 * Monitor gasoline supply in storage tank. Issue warning when supply
 * falls below MIN_PCT % of tank capacity.
 */

#include <stdio.h>

/* constant macros */
#define CAPACITY 80000.0 /* number of barrels tank can hold */
#define MIN_PCT 10 /* warn when supply falls below this
percent of capacity */
#define GALS_PER_BRL 42.0 /* number of U.S. gallons in one barrel */

/* Function prototype */
double monitor_gas(double min_supply, double start_supply);

int
main(void)
{
    double start_supply, /* input - initial supply in barrels */
    min_supply, /* minimum number of barrels left without
    warning */
    current; /* output - current supply in barrels */

    /* Compute minimum supply without warning */
    min_supply = MIN_PCT / 100.0 * CAPACITY;

    /* Get initial supply */
    printf("\nNumber of barrels currently in tank> ");
    scanf("%lf", &start_supply);

    /* Subtract amounts removed and display amount remaining
    as long as minimum supply remains. */
    current = monitor_gas(min_supply, start_supply);

    /* Issue warning */
    printf("Only %.2f barrels are left.\n\n", current);
    printf("**** WARNING ****\n");
```