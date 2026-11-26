```
```cpp
bCompute.Create(L"Compute", WS_CHILD | WS_VISIBLE
| BS_DEFPUSHBUTTON, CRect(CPoint(Home.x+200, 30), CSize(180, 40)),
this, IDC_COMPUTE);
fArial.CreatePointFont(100, L"Arial");
fCourier.CreatePointFont(60, L"Courier");
Initialize();
}
```
```

```
```cpp
void CCode5A::Initialize()
{
int i,j;
double distance;
TWeight.DestroyWindow(); tST.DestroyWindow();
srand(time(0));
for (i=1; i<=N; i++)
{
v[i].Home.x=Home.x+20+rand()%(End.x-Home.x-50);
v[i].Home.y=Home.y+20+rand()%(End.y-Home.y-50);
v[i].rect=CRect(CPoint(v[i].Home.x-10, v[i].Home.y-10),
Home.y-10), CSize(25,25));
}
nEdges=0;
for (i=1; i<=N; i++)
{
e[i][i].Wt=0; e[i][i].ST=0;
for (j=i+1; j<=N; j++)
{
distance=sqrt(pow(double(v[i].Home.x-v[j].Home.x),2)
+pow(double(v[i].Home.y-v[j].Home.y),2));
e[i][j].ST=0; e[j][i].ST=0;
if (distance<R)
{
e[i][j].Wt=1+rand()%99;
nEdges++;
graph_edge[nEdges][1]=i;
graph_edge[nEdges][2]=j;
graph_edge[nEdges][3]=e[i][j].Wt;
}
else
e[i][j].Wt=99;
e[j][i].Wt=e[i][j].Wt;
}
}
}
```
```

```
```cpp
void CCode5A::OnNewGraph()
{
Initialize(); Invalidate();
}
```
```

```
```cpp
void CCode5A::OnPaint()
{
CPaintDC dc(this);
CString s;
int i,j;
}
```
```