display through Invalidate(). The other button bCompute calls OnCompute() to read the number of targets from the input box. OnCompute() creates edit boxes for the radius, starting angle, and sectoral angle as inputs.

OnCompute() also creates bOmni for the omnidirectional and bDir for the directional buttons. These two buttons are important as they activate the two modes of transmission. bOmni calls OmniDirectional() to perform the search for targets according to the omnidirectional transmission, while bDir does the directional transmission by calling OnDirectional().

In the sectoral search, OnDirectional() reads alpha and theta values before calling Cover() to determine the angle \(\phi\) and distance from the center \(r\), based on the target's coordinates. These two values are evaluated from Equations 9.3 and 9.4, respectively. Relative to the center, the sector may point toward the first, second, third, or fourth quadrants. These relative directions can be determined by comparing the coordinates of the target with its center. The following codes inside Cover() verify the direction:

```
tau=atan(u[i].C_Home.y-c.y) / (u[i].C_Home.x-c.x) ;
if (u[i].C_Home.x<c.x && u[i].C_Home.y>=c.y)
    phi=fab(tau) ;
if (u[i].C_Home.x<c.x && u[i].C_Home.y>=c.y)
    phi=PI-fab(tau) ;
if (u[i].C_Home.x<c.x && u[i].C_Home.y<=c.y)
    phi=PI+fab(tau) ;
if (u[i].C_Home.x<c.x && u[i].C_Home.y<=c.y)
    phi=2*PI-fab(tau) ;
tmpsqrt = pow(u[i].C_Home.x-c.x,2.0) + pow(u[i].C_Home.y-c.y,2.0) ;
if ((phi>=alpha && phi<=beta) && (tmp<=radius))
{
    z++;
    Q[z] [t]=i;
}
```

The targets are detected if they belong to the circle or sector in the search operations. A detected target is listed as Q[t][t] where t is its identification number and t is the timeslot of the detection. The information is displayed in the list view window through ShowTable().

The full source codes for Code9A.h and Code9A.cpp are given below:

```
//Code9A.h
#include <afxwin.h>
#include <fstream>
#include <afxcmn.h>
#define IDC_COMPUTE 500
#define IDC_NEWGRAPH 501
#define IDC_OMNI 502
#define IDC_DIR 503
#define M 50/max #targets
using namespace std;
typedef struct //Cartesian points
{
    double x.y;
} PT;
```