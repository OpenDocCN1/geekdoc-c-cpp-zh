```
&& q[w].order<q[p[j]].net .
order)
|| (q[w].order<q[k].order
&& q[w].order<q[p[j]].net .
r++;
max( (max<r> ? r:max);
}
q[k] .Seg[ i ].E = ( (q[k] .order<q[p[ q[k] .Seg[ i ].b+1 ].net .
order) ?max- max) ;
q[k] .Seg[ i ].sb.y+p[ q[k] .Seg[ i ].b ].home.y-20*q[k] .
Seg[ i ].E;
q[k] .Seg[ i ].se.y=q[k] .Seg[ i ].sb.y;
E += abs( q[k] .Seg[ i ].E );
if (q<abs(q[k] .Seg[ i ].E )
Q=abs(q[k] .Seg[ i ].E );
```

The doglegs are quite tricky to draw. In a single-pin interval, one or more doglegs may exist. Therefore, the pin interval will have to be subdivided into several subintervals based on the number of doglegs to allow each dogleg to cross the axis comfortably. For r doglegs inside \((p_a p_{is})\) it is necessary to divide this interval into r + 1 subintervals so that the tracks from the nets will not cross each other. For a dogleg \(d = (d.x, d.y)\) between \(p_i = (p_i.x, p_i.y)\) and \(p_{i+1} = (p_{i+1}.x, p_{i+1}.y)\) the x-coordinate of the dogleg, d.x, is obtained by comparing their gradients that have the same value, as follows:

![](bbox=[0.38, 0.52, 0.62, 0.56])

Since d lies on the single-row axis,

![](bbox=[0.43, 0.63, 0.57, 0.65])

This gives

![](bbox=[0.32, 0.7, 0.68, 0.77])

We can now redraw the segments using the true coordinates of the doglegs. For a net having r doglegs there are r + 1 segments. The segments are

![](bbox=[0.32, 0.85, 0.68, 0.87])

The energies of the segments discussed earlier will now apply to the segments based on their true x- and y-coordinates. With these properly assigned coordinates, the tracks of