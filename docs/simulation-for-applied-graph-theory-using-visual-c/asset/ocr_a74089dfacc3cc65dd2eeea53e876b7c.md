the total number of nodes of the clique. A new graph with randomly located positions in Windows and randomly determined weights on the edges is produced by Initialize(). This graph is later drawn in Windows through OnPaint(). This function also serves to draw the node specified in its argument.

The codes for Code6B are listed as follows:

```
//Code6B.h
#include <afxwin.h>
#include <fstream>
#define IDC_NGRAPH 500
#define IDC_COMPUTE 501
#define N 50
#define R 250
class CCode6B: public CFrameWnd
{
private:
int vCliq[N+1], p[N+1];
int max[N+1];
int maxi,maximum,nCliq;
CPoint Home,End;
CFont fArial,fVerdana;
CPen pColor[N+1];
CButton BnGraph,bCompute;
typedef struct
{
int adj;
} EDGE;
EDGE e[N+1][N+1];
typedef struct
{
CPoint Home;
CRect rct;
} NODE;
NODE v[N+1];
public:
CCode6B();
~CCode6B();
void Multicliques();
afx_msg void OnPaint(),OnNewGraph(),OnCompute();
DECLARE_MESSAGE_MAP()
};
class CMyWinApp: public CWinApp
{
public:
virtual BOOL InitInstance();
};
CMyWinApp MyApplication;
BOOL CMyWinApp::InitInstance()
{
```