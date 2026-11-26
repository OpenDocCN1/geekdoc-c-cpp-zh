The equality nNets = m/2 indicates that all the nets formed from the pins have been selected. This triggers EnergyScheme(), which computes the energies of the segments in every net. The energy scheme starts by placing the nets according to their priority orders from top to bottom. The nets are drawn as horizontal lines in the intervals from their left to right pins. Reference lines are then drawn continuously starting from the first pin, to the second, third, and so forth until the last pin. In running from left to right, the reference lines cross the horizontal lines at several points, which are referred to as doglegs. In this case, the doglegs are said to have partitioned the nets into segments. The following codes in EnergyScheme() create the doglegs and segments:

```
for (k=1;k<=nNets;k++)
{
 q[k].nSeg=0;
 q[k].DL[0]=0; r=1;
 q[k].DL[r]=q[k].e;
 q[k].Seg[r].b=q[k].b;
 for (j=q[k].b+1;j<=q[k].e;j++)
   if ( (q[k].order<q[p[j]].net.order && q[k].order>q[p[j+1]].net.order)
     ||
     (q[k].order>q[p[j]].net.order && q[k].order<q[p[j+1]].net.order)
   {
     q[k].DL[r]=j; q[k].DL[0]++;
     w+=p[j].DL[0]; p[j].DL[w]=k;
     q[k].Seg[r].e=j+1;
     q[k].nSeg++;
     r++;
     q[k].Seg[r].b=j;
   }
 q[k].Seg[r].e=q[k].e; q[k].nSeg++;
 D +=q[k].DL[0];
}
```

Next, the energy of each segment is computed according to the maximum of the heights from the pins bounded in the segment. The energy has a positive value if the net lies above the bounded pins and a negative value if the net is below. The absolute value sum of the energies gives the total energy E. At the same time, the congestion Q and the total number of doglegs are also computed. The following codes show how these activities are performed:

```
for (k=1;k<=nNets;k++)
for (i=1;i<=q[k].nSeg;i++)
{
 max=0;
 for (j=q[k].Seg[i].b+1;j<=q[k].Seg[i].e;j++)
 {
   r=1;
   for (w=1;w<=nNets;w++)
     if (w!=k || w!=p[j].net)
       if (p[j].home.xp[q[k].b].home.x
         && p[j].home.xcp(q[e].e].home.x)
       if (q[w].order>q[k].order
```