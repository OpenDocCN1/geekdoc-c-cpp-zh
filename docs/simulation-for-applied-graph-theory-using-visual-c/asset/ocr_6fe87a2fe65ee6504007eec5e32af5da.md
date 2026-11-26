```
CPoint Q;
double rDistance;
int i,j,k,ii,r=1;
for (i=1;i<=n;i++)
for (j=i+1;j<=n;j++)
for (k=j+1;k<=n;k++)
{
T[r].flag=1;
sort (r,i,j,k);
SLE(r);
for (ii=1;ii<=n;ii++)
if (ii!=i && (ii!=j && ii!=k))
{
rDistance=sqrt(pow(T[r].center.x-P[ii].x,2)+pow(T[r].center.y-P[ii].y,2));
if (rDistance<=T[r].radius)
{
T[r].flag=0; break;
}
}
if (T[r].flag)
{
Q=ConvertCW(T[r].a); dc.MoveTo(Q);
Q=ConvertCW(T[r].b); dc.LineTo(Q);
Q=ConvertCW(T[r].c); dc.LineTo(Q);
Q=ConvertCW(T[r].a); dc.LineTo(Q);
}
r++;
}
}
```

```
void CCode7B::sort (int r,int u,int v,int z)
{
double tmp1,w[4];
int s[4],tmp2,i,k;
s[1]=u; w[1]=P[u].x;
s[2]=v; w[2]=P[v].x;
s[3]=z; w[3]=P[z].x;
for (k=1;k<=3;k++)
for (i=1;i<=2;i++)
if (w[i]>w[i+1])
{
tmp1=w[i]; w[i]=w[i+1]; w[i+1]=tmp1;
tmp2=s[i]; s[i]=s[i+1]; s[i+1]=tmp2;
}
T[r].a=P[s[1]]; T[r].b=P[s[2]]; T[r].c=P[s[3]];
}
```

```
void CCode7B::SLE(int r)
{
int i,j,k,nSle=2;
double a[3] [3],b[3],xsle[3],Sum,p;
a[1] [1]=2*(T[r].a.x-T[r].b.x); a[1] [2]=2*(T[r].a.y-T[r].b.y);
a[2] [1]=2*(T[r].a.x-T[r].c.x); a[2] [2]=2*(T[r].a.y-T[r].c.y);
b[1]=pow(T[r].a.x,2)+pow(T[r].a.y,2)-pow(T[r].b.x,2)-pow
```