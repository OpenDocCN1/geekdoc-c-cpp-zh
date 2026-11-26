
## 9.2.2. Code9A: Centralized Target Detection

The reverse can also be applied. Assuming $u$ has the Cartesian coordinates given by $(u_x, u_y)$, then

$\phi = \tan^{-1} \frac{u_y - c_y}{u_x - c_x},$

$r_u = \sqrt{(u_x - c_x)^2 + (u_y - c_y)^2}.$

Code9A shows the simulation on an antenna for detecting targets in a region. The antenna is assumed to be placed in the middle of a region and is equipped with the capability to perform omnidirectional as well as directional transmissions of signals. The centralized system allows transmissions to be made so that the targets can be detected to produce information such as their distance from the center, their opening angle $\varphi$ from the x-axis in the counterclockwise direction, and their Cartesian (x, y) coordinates.

Figure 9.4 shows an output from Code9A. The output consists of four edit boxes for input, four buttons for activating processes, a drawing area for displaying the antenna and its targets, and a list view window for displaying the results from the antenna sweeps. Code9A illustrates the use of both omnidirectional and directional antennas for detecting targets within their range.

![](img/a8606142bc4a7ea7790e3e66c279b754_289_0.png)

FIGURE 9.4 Output from Code9A for the centralized detection system.

The initial output in the drawing area of Figure 9.4 has a red square in the middle (shown on Windows) to represent the center of the antenna. Both transmission and reception of bounced signals are assumed to be based on this point. Input is first entered in an edit box as the number of sensors that need to be detected. The input becomes active once the GenerateTarget button is pressed, which produces sensors as small dark boxes in the drawing area.

The simulation is performed starting at time t = 0, and this value increases by one by pressing the Omnidirectional or Directional buttons. The Omnidirectional button activates the antenna for a full circle sweep at the indexed radius. The Directional button sweeps the sector, which starts at angle α from the x-axis for angular coverage of θ at the indicated radius. In Figure 9.4, the drawing area displays output at time t = 2 on directional antenna of radius 3 units in the sector, which starts at α = 270° and sweeps for θ = 80°. Three targets are covered in the sector, namely, u1α, u1θ and u2θ. The targets are listed in the list view window together with earlier sweeps at t = 0 (omnidirectional with radius of 4 units) and t = 1 (directional with α = 0°, θ = 80° and a radius of 4 units).

Code9A has Code9A.h and Code9A.cpp as the source files. A single class called CCode9A is used in the application. Table 9.1 lists the variables and objects used in this project. The targets in this application are represented as the array u_i, which is an object in the structure TARGET. The target u_i is displayed in the drawing area with the Cartesian home coordinates declared as CHome and the corresponding Windows coordinates as WHome. The Cartesian coordinates are declared through the structure PT. COrigin is the location of the antenna in Cartesian coordinates while WOrigin is the corresponding Windows coordinates. The number of targets is m out of which z is detected. The targets are numbered in order to differentiate one from another. The detected target number at time t is denoted as Q[t][i].

Input consists of the edits eAlpha and eTheta for the starting and sectorial angles, respectively. For antenna coverage eW is the input for the number of targets while eRadius is the range of coverage in the directional antenna. The output is the drawing area bounded by home and end. Output is also produced in the list view window through table.

| Variable | Type | Description |
|---|---|---|
| alpha, beta, theta | double | Starting, ending, and the sectorial angle in the sweep, respectively |
| bCompute, bTarget, bGraph | CButton | Buttons for Compute, Generate Targets, and New Graph, respectively |
| bOmni, bDir | CButton | Buttons for omnidirectional and directional transmissions, respectively |
| CHome, CEnd | PT | Windows top-left and bottom-right points, respectively, of the drawing area |
| COrigin, WOrigin | PT, CPoint | The Cartesian and Windows coordinates of the antenna, respectively |
| eW, eRadius | CEdit | Edit boxes for the number of targets and range of transmission, respectively |
| eAlpha, eTheta | CEdit | Edit boxes for the starting angle and sectorial angle, respectively |
| home, end | CPoint | Cartesian top-left and bottom-right points, respectively, of the drawing area |
| m, z | int | Total number of targets and number of targets detected, respectively |
| Q[t][i] | int | Target number i at timeslot t |
| radius | double | Radius of transmission of the antenna |
| t | int | Timeslot for the simulation |
| table | CListCtrl | List view window for displaying Q[t][i] |
| u[i] | TARGET | Target i |

Figure 9.5 illustrates the organization of Code9A showing all the functions. The constructor CCode9A() creates the main window, an input edit box for the number of targets, and two buttons, bNGraph and bCompute. The function calls Initialize() to generate random coordinates for the positions of the targets in the drawing area. The targets are drawn using DrawNodes(). They are updated and displayed in the drawing area using OnPaint().

The button bNGraph calls OnNewGraph() to refresh the graph with new coordinates for the targets. The function calls Initialize() for the new random coordinates and updates the display through Invalidate(). The other button bCompute calls OnCompute() to read the number of targets from the input box. OnCompute() creates edit boxes for the radius, starting angle, and sectoral angle as inputs.

OnCompute() also creates bOmni for the omnidirectional and bDir for the directional buttons. These two buttons are important as they activate the two modes of transmission. bOmni calls OmniDirectional() to perform the search for targets according to the omnidirectional transmission, while bDir does the directional transmission by calling OnDirectional().

In the sectoral search, OnDirectional() reads alpha and theta values before calling Cover() to determine the angle \(\phi\) and distance from the center \(r\), based on the target's coordinates. These two values are evaluated from Equations 9.3 and 9.4, respectively. Relative to the center, the sector may point toward the first, second, third, or fourth quadrants. These relative directions can be determined by comparing the coordinates of the target with its center. The following codes inside Cover() verify the direction:

```
tau=atan((u[i].C_Home.y-c.y) / (u[i].C_Home.x-c.x));
if (u[i].C_Home.x<c.x && u[i].C_Home.y>=c.y)
    phi=fabs(tau);
if (u[i].C_Home.x>=c.x && u[i].C_Home.y>=c.y)
    phi=PI-fabs(tau);
if (u[i].C_Home.x<c.x && u[i].C_Home.y<=c.y)
    phi=PI+fabs(tau);
if (u[i].C_Home.x>=c.x && u[i].C_Home.y<=c.y)
    phi=2*PI-fabs(tau);
tmpsqrt = pow(u[i].C_Home.x-c.x,2.0) + pow(u[i].C_Home.y-c.y,2.0);
if ((phi>=alpha && phi<=beta) && (tmpsqrt<=radius))
{
    z++;
    Q[z][t]=i;
}
```

The targets are detected if they belong to the circle or sector in the search operations. A detected target is listed as Q[t][i] where i is its identification number and t is the timeslot of the detection. The information is displayed in the list view window through ShowTable().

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
#define M 50 // max #targets
using namespace std;
typedef struct //Cartesian points
{
    double x, y;
} PT;

typedef struct
{
    PT CHome;
    CPoint WHome;
} TARGET;
class CCode9A : public CFrameWnd
{
private:
    TARGET u[M+1];
    PT COrigin;
    CPoint WOrigin;
    double radius, alpha, theta;
    int Q[M+1][M+1];
    int idc, m, t, z;    //m=#targets, z=#targets detected, t=time
    CListCtrl table;
    CEdit eW, eRadius, eAlpha, eTheta;
    CStatic sRadius, sAlpha, sTheta, sTime;
    CButton bCompute, bTarget, bNGraph;
    CButton bOmni, bDir;
    CPoint home, end;   //Windows home, end
    PT CHome, CEnd; //CHome, CEnd-Cartesian home, end
public:
    CCode9A();
    ~CCode9A();
    void Initialize();
    CPoint ConvertCW(PT);
    PT ConvertWC(CPoint);
    void DrawNodes();
    void Cover(bool);
    void ShowTable();
    afx_msg void OnCompute();
    afx_msg void OnNewGraph();
    afx_msg void OnOmnidirectional();
    afx_msg void OnDirectional();
    afx_msg void OnPaint();
    DECLARE_MESSAGE_MAP();
};

class CMyWinApp : public CWinApp
{
public:
    virtual BOOL InitInstance();
};
CMyWinApp MyApplication;

BOOL CMyWinApp::InitInstance()
{
    m_pMainWnd = new CCode9A;
    m_pMainWnd->ShowWindow(m_nCmdShow);
    return TRUE;
}

//Code9A.cpp
#include "Code9A.h"
#define PI 3.142
