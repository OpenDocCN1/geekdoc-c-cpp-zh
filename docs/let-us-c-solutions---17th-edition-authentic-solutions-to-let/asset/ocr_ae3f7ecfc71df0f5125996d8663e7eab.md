```
#include <math.h>

int main()
{
    float x, y, r, theta;
    printf("\nEnter x and y co-ordinates.");
    scanf("%f %f",&x,&y);
    r = sqrt(x * x + y * y);
    theta = atan2(y, x);
    theta = theta * 180 / 3.14; /* convert to degrees */
    printf("\n r = %f theta = %f\n", r, theta);
    return 0;
}
```

(c) Write a program to receive values of latitude (L1, L2) and longitude (G1, G2), in degrees, of two places on the earth and outputs the distance between them in nautical miles. The formula for distance in nautical miles is:

D = 3963 acos (sin L1 sin L2 + cos L1 cos L2 * cos (G2 - G1)

Program:

/* Calculate distance between two places in Nautical Miles */

```
#include <stdio.h>

#include <math.h> int main()
{
    float lat1, lat2, lon1, lon2, d;
    printf("\nEnter Latitude and Longitude of Place 1:");
    scanf("%f %f",&lat1,&lon1);
    printf("Enter Latitude and Longitude of Place 2:");
    scanf("%f %f",&lat2,&lon2);
```