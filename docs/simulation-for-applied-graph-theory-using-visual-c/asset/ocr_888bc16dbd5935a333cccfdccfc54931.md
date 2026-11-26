```
}
}
a++;
vCliq[a]=p[k];
max[i]++;
}
maximum=max[i];
for (int c=2;c<N;c++)
if (max[c]==maximum)
maximum=max[c];
for (int i=1;i<N;i++)
if (max[i]==maximum)
{
k=0;
for (j=1; j<N; j++)
if (e[i][j] .adj==1)
{
k++;
p[k]=j;
}
vCliq[1]=i;
max[i]=1;
a=1;
for (r=1; r<k; r++)
{
maxi=0;
for (t=r+1; t<=k; t++)
if ((e[p[r]] [p[t]].adj==1)
maxi++;
if (maxi==(k-r))
{
a++;
vCliq[a]=p[r];
max[i]++;
}
}
a++;
vCliq[a]=p[k];
max[i]++; nCliq=max[i];
}
```

```
void CCode6A::OnCompute()
{
CClientDC dc (this);
CString s;
int i,j;
MaxClique();
dc.SelectObject (&pColor[2]); //draw the subgraph
for (i=1;i<=nCliq;i++)
for (j=i+1;j<=nCliq;j++)
{
dc.MoveTo (v[vCliq[i]].Home);
dc.LineTo (v[vCliq[j]].Home);
}
```