```
{
*g = kg * 1000 ;
*t = kg * 0.001 ;
*p = kg * 2.204 ;
}
```

(c) Define a function to compute the distance between two points and use it to develop another function that will compute the area of the triangle whose vertices are A(x1, y1), B(x2, y2), and C(x3, y3). Use these functions to develop a function which returns a value 1 if the point (x, y) lines inside the triangle ABC, otherwise returns a value 0. Would you get any advantage if you develop these functions to work on call be reference principle?

Program:

```
/* Calculate distance between two two points and use the function
to calculate area of triangle given its three vertices */
# include <stdio.h>
# include <math.h>

float distance ( int x1, int y1, int x2, int y2 ) ;
float area ( ) ;
int main()
{
    int x1, x2, y1, y2 ;
    float z, x ;
    printf ( "\nEnter the co-ordinates of two points : " ) ;
    scanf ( "%d%d%d%d%d", &x1, &y1, &x2, &y2 ) ;
    z = distance ( x1, y1, x2, y2 ) ;
    printf ( "\nDistance between Two points = %f\n", z ) ;
    x = area() ;
    printf ( "\nArea of the triangle = %f\n", x ) ;
    return 0 ;
}

/* Function to calculate distance */
float distance ( int x1, int y1, int x2, int y2 )
{
    float m, d ;
    m = pow ( ( x2 - x1 ), 2 ) + pow ( ( y2 - y1 ), 2 ) ;
    d = sqrt ( m ) ;
```