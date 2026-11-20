![](bbox=[0.35, 0.15, 0.65, 0.4])

+   given two line segments $ab$ and $cd$ and vector $v$, determine if, compared to orientation of $cd$, orientation of $ab$ is more close, less close, or equally close to the orientation of $v$

+   can be determined from result of computation involving dot products

+   prefDir(a,b,c,d,v) = |d-c|^2 ((b-a) \cdot v)^2 - |b-a|^2 ((d-c) \cdot v)^2

+   if prefDir(a,b,c,d,v) is positive, negative, or zero, then compared to orientation of cd, orientation of ab is more close, less close, or equally close to orientation of v, respectively