```
FixedPoint current_temp(21.57); // Current temperature in degrees Celsius
FixedPoint target_temp(23.06); // Target temperature in degrees Celsius

std::cout << "Current temperature (rounded to nearest 0.1): ";
current_temp.print();
std::cout << "Target temperature (rounded to nearest 0.1): ";
target_temp.print();
return 0;
}
```

In the print() function, we use std::round() to round the temperature value to the nearest 0.1 degree. This is done by multiplying the value by 10, rounding it to the nearest integer, and then dividing by 10 to get the final result.

By rounding the temperature values to the nearest 0.1 degree, we ensure that the system displays user-friendly values while maintaining the precision required for the control system's calculations. This is