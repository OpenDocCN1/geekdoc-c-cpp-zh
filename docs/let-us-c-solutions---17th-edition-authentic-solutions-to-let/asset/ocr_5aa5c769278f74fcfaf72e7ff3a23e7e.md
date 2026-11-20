```
lat1 = lat1 * 3.14 / 180;
lat2 = lat2 * 3.14 / 180;
lon1 = lon1 * 3.14 / 180;
lon2 = lon2 * 3.14 / 180;
d = 3963 * acos (sin (lat1) * sin (lat2) + cos (lat1) * cos (lat2)
• cos (lon2 - lon1));
printf ("Distance between Place1 and Place 2: %f\n", d);
return 0;
}
```

(d) Wind chill factor is the felt air temperature on exposed skin due to wind. The wind chill temperature is always lower than the air temperature, and is calculated as per the following formula:

wcf = 35.74 + 0.6215t + (0.4275t - 35.75) * v ^ 0.16

where t is the temperature and v is the wind velocity. Write a program to receive values of t and v and calculate wind chill factor.

# Program:

```
/* Calculation of wind chill factor */
```

```
#include <stdio.h>

#include <math.h>

int main()
{
float temp, vel, wcf;
printf ("\nEnter values of temp and velocity.");
scanf ("%f %f", &temp, &vel);
wcf = 35.74 + 0.6215 * temp + (0.4275 * temp - 35.75)
• pow (vel, 0.16);
printf ("Wind Chill Factor = %f\n", wcf);
```