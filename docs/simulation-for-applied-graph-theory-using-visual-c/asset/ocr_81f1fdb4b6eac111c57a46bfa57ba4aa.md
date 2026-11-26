```
{
    dc.MoveTo(que[i].x,que[i].y);
    dc.LineTo(que[i+1].x,que[i+1].y);
}
dc.MoveTo(que[1].x,que[1].y);
dc.LineTo(que[top].x,que[top].y);
b=top;
c=n-top;
while(i)
{
    if(c>2)
    {
        for(i=1;i<=n;i++)
            for(j=1;j<=b;j++)
            {
                if(p[i].x==que[j].x && p[i].y==que[j].y)
                {
                    p[i].x=0;
                    p[i].y=-1;
                }
            }
    }
    for(j=1;j<=n;j++)
        for(i=n-1;i>=1;i--)
            if((p[i].y < p[i+1].y) || ((p[i].y==
            p[i+1].y) && (p[i].x<p[i+1].x)))
            {
                tmp=p[i];
                p[i]=p[i+1];
                p[i+1]=tmp;
            }
    for(j=1;j<=c;j++)
        for(i=1;i<=c-1;i++)
            if(((p[i].x-p[i+1].x)*(-p[i+1].
            y+p[i].x)*(-p[i+1].x-p[i][1].x)
            *((-p[i].y+p[i][1].y)<0) ||
            ((p[i].x-p[i+1].x)*(-p[i+1].
            y+p[i].y)-(p[i+1].x-p[i][1].x)
            *((-p[i].y+p[i][1].y)<0) &&
            (sqrt(double((p[i].x-p[i][1].x)*
            (p[i].x-p[i][1].x)+(p[i].y-p[i].y)*
            (p[i].y-p[i].y)) <
            sqrt(double((p[i+1].x-p[i+1].x)*
            (p[i+1].x-p[i+1].x)+(p[i+1].y-p[i+1].y)*
            (p[i+1].y-p[i+1].y))))
            {
                tmp=p[i];
                p[i]=p[i+1];
                p[i+1]=tmp;
            }
}
```