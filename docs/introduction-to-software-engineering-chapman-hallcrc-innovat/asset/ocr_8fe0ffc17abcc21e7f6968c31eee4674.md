```
```c
#include <stdio.h>
#include <math.h>
#define PI 3.14159
static double old[3][3] =
{
    {0.0, 0.0, 0.0},
    {0.0, 0.0, 0.0},
    {0.0, 0.0, 0.0}
};
static double new[3][3] =
{
    {1.0, 0.0, 0.0},
    {0.0, 1.0, 0.0},
    {0.0, 0.0, 1.0}
};
static double trans[3][3] =
{
    {0.0, 0.0, 0.0},
    {0.0, 0.0, 0.0},
    {0.0, 0.0, 0.0}
};
static double x, y, z, theta = PI, phi = PI, psi = 2* PI ;

/* function prototypes */
void get_angles(void)
void move_to(double x, double y, double z);
void draw_to(double x, double y, double z);

int main(void)
{
    int i, j, k, count, p, q, r, s, t, u, v, w, a, b, c, d, e, f, g, h, l, m, n, o;
    for (count = 1; count < = 500; count ++)
    {
        get_angles();
        get_transformation_matrix(theta,phi,psi);
        for(i = 0; i < = 3-1; i ++)
        {
            for (j = 0; j < = 3-1; j ++)
            {
                new[i][j] = 0.0;
                for (k = 0; k < = 3-1; k++)
```
```