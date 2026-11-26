OnCompute() initially assigns the value of 1 to all nodes. Next, each node $v_i$ for $i = 1, 2, ..., N$ is compared to every other node $v_j$ for $j = 1, 2, ..., i - 1$ in the graph. If $v_i$ and $v_j$ are adjacent and the cochannel distance between them is above the given threshold value, then a number $k$ is matched to the color of $v_j$ starting at 1 upward. The first value of $k$ that differs from the color of $v_j$ becomes the assigned channel for $v_i$. With this assignment, all other information regarding the number of nodes assigned to each channel is updated. The total number of colors is given by $kMax$, which is obtained by counting the number of different channels assigned to the nodes.

The full listing of the codes is given as follows:

```
//Code3C.h
#include <afxwin.h>
#include <time.h>
#include <math.h>
#include <afxcgraph.h>
#define N 20
#define IDC_NGRAPH 501
#define IDC_COMPUTE 502

class CCode3C: public CFrameWnd
{
private:
    CPoint home, end;
    CButton bNGraph,bCompute;
    CStatic sN,sCoc,sAdJ;
    CEdit en,eCoc,eAdJ;
    CFont fArial10,fArial8;
    CPen pColor[N+1];
    CListCtrl adjTable,cocTable;
    int idc,n,adjRange,cocRange; //n=#nodes
    int vChannel[N+1],kMax; //kMax=max #channels
    typedef struct
    {
        int channel; //allocated channels
        bool adj[N+1]; //adjacency: 0=no, 1=yes
        bool coc[N+1]; //co-channel: 0=no, 1=yes
        CPoint home;
        CRect rct;
    } NODE;
    NODE v[N+1];
public:
    CCode3C();
    ~CCode3C() { }
    afx_msg void OnPaint();
    afx_msg void OnCompute();
    afx_msg void OnNewGraph();
    void Initialize(); showTable();
    void NodeUpdate(int);
    DECLARE_MESSAGE_MAP();
};
```