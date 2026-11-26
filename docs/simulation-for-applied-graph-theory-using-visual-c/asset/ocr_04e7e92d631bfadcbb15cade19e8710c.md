```
//Code5B.h
#include <afxwin.h>
#include <afxcmn.h>
#include <math.h>
#include <time.h>
#define N 10
#define R 250
#define IDC_NGRAPH 501
#define IDC_TWEIGHT 502
#define IDC_TST 503
#define IDC_COMPUTE 600

class CCode5B: public CFrameWnd
{
private:
    CButton bNGraph,bCompute;
    CPoint Home,End;
    CFont fCourier,fArial;
    CListCtrl tWeight,tST;
    int msgEdge;
    int graph_edge[N+1][N+1];
    int tree[N+1][N+1];
    int sets[N+1][N+1];
    int top[N+1];
    int MSTcost;

    typedef struct
    {
        CPoint Home;
        Crect rct;
    } NODE;
    NODE v[N+1];

    typedef struct
    {
        int Wt;
        bool ST;
    } EDGE;
    EDGE e[N+1][N+1];

public:
    CCode5B();
    ~CCode5B() {}
    afx_msg void OnPaint();
    afx_msg void OnCompute();
    afx_msg void OnNewGraph();
    virtual BOOL PreCreateWindow();
    void Kruskal(),ShowResults(),SortEdges(),Initialize(),UpdateNodes();
    int FindNode(int);
    DECLARE_MESSAGE_MAP();
};

class CMyWinApp: public CWinApp
{
public:
    virtual BOOL InitInstance();
```