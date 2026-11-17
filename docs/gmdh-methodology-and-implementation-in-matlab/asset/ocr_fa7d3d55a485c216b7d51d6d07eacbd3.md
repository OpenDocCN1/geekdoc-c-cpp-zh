```
= work[6]:
work[6] = -0.842936 - 10.5842 * 4.8077 + 17.7297 * 6.4686
+ 1.97805 * ^ 4.80772 - 1.0362 * 6.4686^2
- 2.34478 * 4.8077 * 6.4686 - 7.5993
```

We further decrement iter by 1 so that iter = 1.

```
iter = 1, nz = 2^iter-1 = 1; n1 = 2^iter = 2;
nzz = nz = 1; n11 = n1 = 2.
work[5] = -0.551931 - 14.9265 * -49.1160 + 0.13005 * (-7.5993)
-0.904898 * (-49.1160)^2 - 0.00157262 * (-7.5993)^2
+0.202222 * (-49.1160)(-7.5993)
```

When iter = 0 the estimated value is returned as y = work[3], otherwise updated is needed as follows:

```
work[j] = work[n11 + j], where j = 1, ..., nzz
```

So far, we have only considered one row of the data set. This process is carried out for the number of testing data set.

# Function 2.2 comp

```
function [yy,itr]=comp(zz,itree,tree,iter)
it = iter; Xlayer
iter(1) = 1; \Initialize
i = 1;
q=0; r=0;
%Step 1: Generate vector 'itr' from 'itree'
while (r == 0) %ot equal to [I]
n = 0; Xlayer
ln = power(2,double(i+1));
n1 = power(2,double(i));
nz = power(2,double(i+1))-1;
j = n1;
while (q == 0) %ot equal to [II]
jj = floor(itr(m+1));
```