```
```cpp
{
CClienDC dc(this);
CString s;
Point tmp;
int i, j, K=0, a=1, b, C;
for (j=1; j<=n; j++)
  for (i=1; i<=n-1; i++)
    if ((p[i] .y < p[i+1].y) || ((p[i] .y==p[i+1].y) &&
        (p[i] .x<p[i+1].x)))
    {
      tmp=p[i];
      p[i]=p[i+1];
      p[i+1]=tmp;
    }
  for (j=1; j<=n; j++)
    for (i=1; i<=n-1; i++)
      if (((p[i] .x-p[i+1].x) * (-p[i+1] .
      y+p[1] .y) - (p[i+1].x-p[i[1] .x) *
      *((-p[i] .y+p[1] .y) * 0) ||
      y+p[1] .y) - (p[i+1].x-p[i[1] .x) *
      *((-p[i] .y+p[1] .y) * (-p[i+1] .
      x+(p[i].y-
      p[i+1].x) + (p[i] .y-
     {
      p[i+1] .y) * (p[i] .y-p[i+1] .y))))
     {
      tmp=p[i];
      p[i]=p[i+1];
      p[i+1]=tmp;
     }
  top=0;
  que[++top]=p[1];
  que[++top]=p[2];
  que[++top]=p[3] ;//top3
  for (i=4; i<=n; i++)
    {
      if (((p[i] .x-que[top-1] .x) * (-que[top] .y+que[top-1] .y) -
      (que[top] .x-que[top-1] .x) * (-p[i] .y+que[top-1] .y) > 0))
      {
        //turn right
        que[top]=p[i] ;
        top--;
      }
      else
      {
        que[++top]=p[i] ;
      }
    }
  for (i=1; i<top; i++)
```
```