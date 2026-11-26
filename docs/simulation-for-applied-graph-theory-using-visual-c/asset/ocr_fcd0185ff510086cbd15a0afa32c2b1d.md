![](bbox=[0.16, 0.11, 0.84, 0.49])

# FIGURE 6.11 Organization of Code6C.

The codes in Code6C are given as follows:

```
//Code6C.h
#include <afxwin.h>
#include <fstream>
#define IDC_NGRAPH 500
#define IDC_COMPUTE 101
#define N 50
#define R 250

class CCode6C: public CFrameWnd
{
private:
    int vCliq[N+1],p[N+1];
    int max[N+1];
    int maxi,maximum,nCliq;
    CPoint Home,End;
    CFont fArial,fVerdana;
    CPen pColor[N+1];
    CButton bNGraph,bCompute;

typedef struct
{
    int adj;
} EDGE;
EDGE e[N+1] [N+1];
```