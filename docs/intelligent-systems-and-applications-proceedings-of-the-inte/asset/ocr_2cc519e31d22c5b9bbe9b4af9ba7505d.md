# 4 The Whole Diagonal Computation Method

Consider the diagonal d=2 in Table 1. If k=1 and the LV Algorithm is used, the values of this diagonal which are larger than 1 will all not be computed. However, in our algorithm, as shown in the case illustrated in Fig. 1, we need to find the last element of the diagonal. Thus we need to modify the LV Algorithm. The modified algorithm uses a procedure, namely Procedure whole_diagonal.

By using the Procedure whole_diagonal on diagonal d, we can find the value D(i,m), where i=d+m. If D(i,m)=a and a<k, where k is a temporary NND(P,T), we can ignore the values from D(m+1,m) to D(i+(k-a-1),m). We will again use Procedure whole_diagonal to obtain D(i,m) on diagonal d+(a-k).

```
Procedure: whole_diagonal(d, e)
Input: d and e
Output: The last element of the diagonal d
x=e
while Ld,x#m do
    x=x+1
    if Ld,x is unknown then
        i1:= j=d-x+1; j1:=d+x-1
        while i#x do
            if Li,j is unknown then
                r1=min (max (Li,j-1+1, Li-1,j-1, Li+1,j-1+1) , m)
                Li,j=r1+ LCA (r1,d) |
            end if
            r=min (max (Li,j-1+1, Li-1,j-1, Li+1,j-1+1) , m)
            Li,j=r2+ LCA (r2,d) |
            i=i+1; j=j+1; r=r-1;
        end while
        r=min (max (Ld,x-1+1, Ld+1,x-1, Ld+1,x-1+1) , m)
        Ld,x=r+ LCA (r,d) |
    end if
end while
return x
```

Having Algorithm 2, we now give Algorithm 3 to solve the nearest neighbor searching problem.

```
Algorithm 3: The Whole Diagonal Computation method to solve the nearest neighbor searching problem.
Input: T = t1t2...tn and P = p1p2...pm.
Output: All ended locations of NN(P, T) s.
Initialization:
For all d, 0<=d<=n, Ld,-1=-1
For all e, -1<=e<=m, Ln+1,e=e=-1
For all -(k+1)<=d<=-1, Ld,e=e if -1<=e<=|d|
```