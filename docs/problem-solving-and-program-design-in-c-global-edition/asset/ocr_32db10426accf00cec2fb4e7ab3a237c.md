| Product Category | Additional Data |
|---|---|
| Meats | character indicating meat type ('R' for red meat, 'P' for poultry, 'F' for fish) date of packaging expiration date |
| Produce | character ('F' for fruit or 'V' for vegetable) date received |
| Dairy | expiration date |
| Canned goods | expiration date (month and year only) aisle number (an integer) aisle side (letter 'A' or 'B') |
| Nonfoods | character indicating category ('C' for cleaning product, 'P' for pharmacy, 'O' for other) aisle number (an integer) aisle side (letter 'A' or 'B') |

A data line for canned corn would be

```
corn 89C 11 2000 12B
```

The corn costs 89 cents, expires in November of 2000, and is displayed in aisle 12B.

+   9. Create a structure type to represent a battery. A `battery_t` variable's components will include the voltage, how much energy the battery is capable of storing, and how much energy it is currently storing (in joules). Define functions for input and output of batteries. Create a function called `power_device` that (a) takes the current of an electrical device (amps) and the time the device is to be powered by the battery (seconds) as input parameters and (b) takes a battery as an input/output parameter. The function first determines whether the battery's energy reserve is adequate to power the device for the prescribed time. If so, the function updates the battery's energy reserve by subtracting the energy consumed and then returns the value true (1). Otherwise, it returns the value false (0) and leaves the energy reserve unchanged. Also, define a function named `max_time` that takes a battery and the current of an electrical device as input parameters and returns the number of seconds the battery can operate the device before it is fully