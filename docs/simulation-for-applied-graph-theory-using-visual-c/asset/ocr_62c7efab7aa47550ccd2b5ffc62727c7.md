```
v[u].act=v[u].ast+v[u].len;
v[u].sta=1;
PE[AsPEI].v[0]++;
PE[AsPEI].v[1]=u;
PE[AsPEI].prt=v[u].act;
PE[AsPEI].pel+=v[u].len;
}
}
}
```

```
void CCode88::Scheduler()
{
CClientDC dc(this);
CString s;
CRect rtc;
int u,i,j,k,r,m,AsPE;
int HiDom,HiDomIndex,HiDomPE,LoDom,LoDomIndex,tmp;
CPen penGray(PS_SOLID,1,TextColor);

dc.SelectObject(penGray);
for (j=1;j<=n;j++)
{
u=v[j].sort;
if (v[u].sta)
{
//calculate hrt
HiDomIndex=1;
HiDom=v[u].pre[HiDomIndex];
v[u].hrt=v[HiDom].act+v[u].preCom[HiDomIndex];
for (i=1;i<=v[u].pre[0];i++)
{
r=v[u].pre[i];
if ((v[u].hrt<v[r].act+v[u].preCom[i])
v[u].hrt=v[r].act+v[u].preCom[i];
HiDomIndex=i;
}
}
// calculate lrt
// (v[u].pre[0]=1)
else
{
LoDomIndex=(HiDomIndex==1)?2:1;
LoDom=v[u].pre[LoDomIndex];
v[u].lrt=v[LoDom].act+v[u].preCom[LoDomIndex];
for (i=1;i<=v[u].pre[0];i++)
{
if (i!=HiDomIndex)
{
r=v[u].pre[i];
if ((v[u].lrt<v[r].act+v[u].preCom[i])
v[u].lrt=v[r].act+v[u].preCom[i];
}
}
}
}
```