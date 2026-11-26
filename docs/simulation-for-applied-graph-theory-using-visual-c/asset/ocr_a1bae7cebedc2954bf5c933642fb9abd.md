```
typedef struct
{
    CPoint Home;
    CRect rct;
} NODE;
NODE v[N+1];
```

```
typedef struct
{
    int Wt;
    bool ST;
} EDGE;
EDGE e[N+1][N+1];
```

```
public:
    CCode5A();
    ~CCode5A();
    afx_msg void OnPaint();
    afx_msg void OnCompute();
    afx_msg void OnNewGraph();
    void Kruskal(), ShowResults(), SortEdges(), Initialize(), UpdateNodes();
    Init ToolBar(int);
    DECLARE_MESSAGE_MAP();
};
```

```
class CMyWinApp: public CWinApp
{
public:
    virtual BOOL InitInstance();
};
CMyWinApp MyApplication;
```

```
BOOL CMyWinApp::InitInstance()
{
    m_pMainWnd=new CCode5A;
    m_pMainWnd->ShowWindow(m_nCmdShow);
    return TRUE;
}
```

```
//Code5A.cpp
#include "Code5A.h"
BEGIN_MESSAGE_MAP(CCode5A,CFrameWnd)
    ON_WM_PAINT()
    ON_BN_CLICKED(IDC_COMPUTE,OnCompute)
    ON_BN_CLICKED(IDC_NGRAPH,OnNewGraph)
END_MESSAGE_MAP()
```

```
CCode5A::CCode5A()
{
    Home=CPoint(30,100); End=CPoint(500,700);
    Create(NULL,L"Kruskal's Algorithm for Minimum Spanning Tree",
    WS_OVERLAPPEDWINDOW,CRect(0,0,1000,800));
    bnGraph.Create(L"New Graph",WS_CHILD | WS_VISIBLE | BS_DEFPUSHBUTTON,
    CRect(CPoint(30,30),CSize(180,40)),this,IDC_NGRAPH);
}
```