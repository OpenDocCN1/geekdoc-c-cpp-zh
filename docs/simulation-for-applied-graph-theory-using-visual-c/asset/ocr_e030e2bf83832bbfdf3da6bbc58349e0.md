```
afx_msg void OnPaint();
afx_msg void OnCompute();
afx_msg void OnNewGraph();
void Kruskal(), ShowResults(), SortEdges(), Initialize(), UpdateNodes();
int FindNode(int);
DECLARE_MESSAGE_MAP();
};
```

```
class CMyWinApp : public CWinApp
//Code5.cpp
#include "Code5C.h"
BEGIN_MESSAGE_MAP(CCode5C,CFrameWnd)
ON_WM_PAINT()
ON_BN_CLICKED(IDC_COMPUTE,OnCompute)
ON_BN_CLICKED(IDC_NGRAPH,OnNewGraph)
END_MESSAGE_MAP()
```

```
CCode5C::CCode5C()
{
Home:CPoint(30,100); End:CPoint(500,700);
Create(NULL,L"Kruskal's Algorithm for broadcasting problems in a
network");
WS_OVERLAPPEDWINDOW,CRect(0,0,1000,0));
bGraph.Create(L"Ad Hoc Wireless Network",WS_CHILD | WS_VISIBLE |
BS_DEFPUSHBUTTON,
CRect(CPoint(30,30),CSize(180,40)),this,IDC_NGRAPH);
bCompute.Create(L"Compute Minimum Cost",WS_CHILD | WS_VISIBLE |
BS_DEFPUSHBUTTON,CRect(CPoint(Home.x+200,30),CSize(180,40)),
this,IDC_COMPUTE);
fArial.CreatePointFont(100,L"Arial");
fCourier.CreatePointFont(60,L"Courier");
Initialize();
}
```

```
void CCode5C::Initialize()
{
int i,j;
double distance;
tWeight.DestroyWindow(); tST.DestroyWindow();
srand(time(0));
for (i=1;i<=N;++i)
{
v[i].Home.x=Home.x+20+rand()%(End.x-Home.x-50);
v[i].Home.y=Home.y+20+rand()%(End.y-Home.y-50);
v[i].rect=CRect(CPoint(v[i].Home.x-10,v[i].
Home.y-10),CSize(25,25));
}
nEdges=0;
for (i=1;i<=n;++i)
{
e[i][i].Wt=0; e[i][i].ST=0;
for (j=i+1;j<=N;j++)
{
distance=sqrt(pow(double(v[i].Home.x-v[j].Home.x),2)
```