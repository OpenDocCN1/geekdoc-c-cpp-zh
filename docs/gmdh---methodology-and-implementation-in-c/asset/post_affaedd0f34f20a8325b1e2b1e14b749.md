
```c
xty[4] = xty[4] + ((pow(x[k][z], 2.0)) * y[k]);
xty[5] = xty[5] + ((pow(x[k][h], 2.0)) * y[k]);
xty[6] = xty[6] + (x[k][z] * x[k][h] * y[k]);

// Stage: # 2: Compute the coefficients xyx[] via regression analysis using function coeff()
iflag = coeff(); // compute the coefficients xyx[] via regression analysis
if (iflag == 0)
{
    for (i = 1; i < 7; i++)
    {
        poly[i][j] = xty[i]; // the coefficients in poly[][]
        //fprintf(gmth, "\npoly[%d][%d] = %g*", i, 1, xty[i]);
    }
}

// Stage: # 3: Construct new variables z1, z2, ..., xnm-1/2)
for (k = 1; k < (n+1); k ++)
{
    ww = poly[1][1] + poly[2][1]*x[k][z] + poly[3][1]*x[k][h];
    ww = ww + poly[4][1]*pow(x[k][z], 2.0) + poly[5][1]*pow(x[k][h], 2.0);
    ww = ww + poly[6][1]*x[k][z]*x[k][h];
    ww = ww + poly[7][1]*x[k][z]*x[k][h];
    work[k][i] = ww;
}
ind[i] = 100*(nt+10) + (h+10); //key for tree generation
if (i == nt)
{
    goto end;
}
i = i + 1; // increment counter for # of polynomials, z1
}
}

//completed construction of m*(m-1) / 2 new variables

end ;
l = 4;

// Stage: # 4: Use checking data set to compute the goodness of fit statistics
for (i = 1; i < (nc+1); i ++) // only checking data considered
    ywork[i] = y[i+nt]; //y
for (j = 1; j < (l+1); j++) // for each new variable, z1
{
    for (i = 1; i < (nc+1); i++)
        xwork[i][j] =
    //compute the goodness of fit statistics
    st = st + ...
    //fprintf(gmth, "\n%d[%d] = st = %g\n", j, st);
    d[j] = st; //save external criterion values (EC) for each new variable, z1
    index[j] = j; //generate index
}

// Stage: # 5: Sort values of the statistics from low to high

if (I > 0)
{
    sort(); //sort index according to best EC sorting
    //fprintf(gmdh, "\nTVRN=");
    for (j = 1; j <= l; j++)
    {
        fprintf(gmdh, "%d[%d] = %d[%f", index[j], d[index[j]]); //save best index and EC
    }
}
rms = fi * double(m);
m = m + round(rms);
if (m > l)
{
    m = l; //kluge lower bound
}
//the largest number of var is set to 75
if (m > 75)
{
    m = 75; //kluge upper bound
}
if (m < mn)
{
    m = mn; //kluge with defined bound
}

// Stage: # 6: Grow tree from

for (j = 1; j < (mn-1); j++)
{
    itree[iter][j] = ind[index[j]]; //define tree using keys for best index
    fprintf(gmdh, "\ntree[%d][%d] = %d", iter, j, ind[index[j]]);
    for (k = 1; k < 7; k++)
    {
        itree[iter][j][k] = poly[k][index[j]];
        fprintf(gmdh, "\ntree[%d][%d][%d] = %g", iter, j, k, tree[iter][j][k]);
    }
}

//test for convergence of gmdh algorithm

if (niter == 0)
{
    test = d[index[1]] - dmin + 0.0000005;
    //fprintf(gmdh, "\ntest = %d[0 > %d", d[index[1]], dmin);
    if (test > 0.0)
    {
        conv(); //convergence test
        return;
    }
}
else
{
    if (iter == niter)
    {
        conv(); //convergence test
        return;
    }
}

// Stage: # 7: Determine minimum external criterion checking error and coefficient of correlation

dmin = d[index[1]]; //minimum external criterion (EC) value
fprintf(gmdh, "\nLevel number = %d", iter);
fprintf(gmdh, "\nNo. variables saved = %d\nnum value(summed over checking set) = %f\n", m, sum);
ma[iter] = m;
iter = iter + 1;
for (i = 1; i < (n+1); i++)
    for (j = i; j < (m+1); j++)
        x[i][j] = work[i][index[j]];
sum = 0.00;
for (i = 1; i < (nt+1); i++)
    sum = sum + y[i];
sum = sum / nt;
sum1 = 0.00;
sum2 = 0.00;
for (i = 1; i < (nt+1); i++)
    sum1 = sum1 + pow((sum - x[i][1]), 2.0);
    sum2 = sum2 + pow((y[i] - sum), 2.0);
sum = sum1 / sum2;
fprintf(gmdh, "\nsum = %f\n", sum);
}
```

Let us illustrate with six input parameters (Example 2 in Section 2.3.2), so we have p = 15 pairs of inputs obtained from the relationship p = m(m - 1)/2, where m = 6. These pairs are as follows:

(x1,1, x1,2), (x1,1, x1,3), (x1,1, x1,4), (x1,1, x1,5), (x1,1, x1,6),
(x1,2, x1,3), (x1,2, x1,4), (x1,2, x1,5), (x1,2, x1,6), (x1,3, x1,4),
(x1,3, x1,5), (x1,3, x1,6), (x1,4, x1,5), (x1,4, x1,6), (x1,5, x1,6)

and the indices (1, 2), (1, 3), ... (5, 6) are used to compute the keys: ind(1) = 100*(i+10) + (j+10) such that:

1112 1113 1114 1115 1116 1213
1214 1215 1216 1314 1315 1316
1415 1416 1516

For each level (layer), let the first six best objective function (external criterion) values be arranged as:

d[10], d[6], d[13], d[7], d[8], d[12]
d[6], d[4], d[1], d[7], d[2], d[3]
d[1], d[8], d[5], d[2], d[4], d[3]

For example, in level 1, we find the values of ind in positions 10, 6, 13, 7, 8 and 12 leading to 1314, 1213, 1415, 1214, 1215 and 1316 respectively; in level 2, we find the values of ind in positions 6, 4, 1, 7, 2 and 3 leading to 1213, 1115, 1112, 1214, 1113 and 1114 respectively; in level 3, we find the values of ind in positions 6, 4, 1, 7, 2 and 3 leading to 1112, 1215, 1116, 1113, 1115 and 1114 respectively. Using these two pieces of information, the keys for the tree are generated as follows:

```
itree = 1314 1213 1415 1214 1215 1316
        1213 1115 1112 1214 1113 1114
        1112 1215 1116 1113 1115 1114
```

The best m coefficients are stored in the tree structure for each level such that:

```
tree[iter][j][k] = poly[k][index[j]]; j = 1, ..., 6; k = 1, ..., m
```

## 2.2.2 Evaluate the Ivakhnenko polynomial using the tree of polynomials generated

This function comp() listed in Function 2.2 uses the tree of polynomials generated in gmdh() to evaluate the Ivakhnenko polynomial (Equation 2.1) for some value of the variables x1, x2, ..., xm. We will continue with the six input parameters used in gmdh() for which,

```
itree = 1314 1213 1415 1214 1215 1316
        1213 1115 1112 1214 1113 1114
        1112 1215 1116 1113 1115 1114
```

There are basically two steps involved in this subroutine:

- Step 1: Generate vector 'itr' from 'itree': Comp6().

At the time of accessing this subroutine, the value of the layer or level is given by iter = 3.

There are some initializations such as itr[1] = 1; i = 1.

```c
Loop 1: For l = 0, mn = 2^l = 1; n1 = 2^(l+1) = 2; nz = 2^(l+2) - 1 = 3; j = n1 = 2;

Loop 2:

jj = itr[1 + l] = itr[1] = 1;
xx = itree[iter[jj]] = itree[3][1] = 1112
itr[2] = itree[iter[jj]]/100 - 10 = itree[3][1]/100 - 10 = (1112/100) - 10 = 1
iz = itree[iter[jj]]/100 = itree[3][1]/100 = (1112/100) = 11
itr[3] = xx - 100 * iz - 10 = 1112 - 100 * 11 - 10 = 2
j = j + 2 = 4

itr[1, 2, 3] = [1 1 2];

Loop 2 continues if j < nz, otherwise l = l + 1 and Loop 1 continues

iter = iter - 1 = 2

i = i + 1 = 2

mn = 2^l = 2; n1 = 2^(l+1) = 4; nz = 2^(l+2) - 1 = 7; j = n1 = 4

jj = itr[1 + l] = itr[2] = 1;
xx = itree[iter[jj]] = itree[2][1] = 1213
itr[4] = itree[iter[jj]]/100 - 10 = itree[2][1]/100 - 10 = (1213/100) - 10 = 2
iz = itree[iter[jj]]/100 = itree[2][1]/100 = (1213/100) = 12
itr[5] = xx - 100 * iz - 10 = 1213 - 100 * 12 - 10 = 3
j = j + 2 = 6

itr[1, 2, 3, 4, 5] = [1 1 2 2 3]

Loop 2 continues if j < nz, otherwise l = l + 1 and Loop 1 continues

(Note: j = 6; nz = 7 therefore, we are still in Loop 2: iter = 2 and i = 2

and previous conditions hold)

mn = 2^l = 2; n1 = 2^(l+1) = 4; nz = 2^(l+2) - 1 = 7; j = n1 = 4

jj = itr[1 + l] = itr[2] + 1 = itr[3] = 2;
xx = itree[iter[jj]] = itree[2][2] = 1115
itr[4] = itree[iter[jj]]/100 - 10 = itree[2][2]/100 - 10 = (1115/100) - 10 = 1
iz = itree[iter[jj]]/100 = itree[2][2]/100 = (1115/100) = 11
itr[5] = xx - 100 * iz - 10 = 1115 - 100 * 11 - 10 = 5
j = j + 2 = 8

itr[1, 2, 3, 4, 5, 6, 7] = [1 1 2 2 3 1 5]

Loop 2 continues if j < nz, otherwise l = l + 1 and Loop 1 continues

(Note: j = 8; nz = 7 therefore, control goes to Loop 1 after the following conditions)

iter = iter - 1 = 1

i = i + 1 = 3

mn = 2^l = 4; n1 = 2^(l+1) = 8; nz = 2^(l+2) - 1 = 15; j = n1 = 8

jj = itr[nn + l] = itr[4] = 2;
xx = itree[iter[jj]] = itree[1][2] = 1213
itr[8] = itree[iter[jj]]/100 - 10 = itree[1][2]/100 - 10 = (1213/100) - 10 = 2
iz = itree[iter[jj]]/100 = itree[1][2]/100 = (1213/100) = 12
itr[9] = xx - 100 * iz - 10 = 1213 - 100 * 12 - 10 = 3
j = j + 2 = 10
itr[1, 2, 3, 4, 5, 6, 7, 8, 9] = [1 1 2 2 3 1 5 2 3]
Loop 2 continues if j < nz, otherwise l = l+1 and Loop 1 continues

(Note: j = 10; nz = 15 therefore, we are still in Loop 2: iter = 1 and i = 3
and previous conditions hold, and l = l + 1 = 1)
nn = 2^l = 4; n1 = 2^(l+1) = 8; nz = 2^(l+2) - 1 = 15; j = n1 = 8
jj = itr[nn + l] = itr[4 + 1] = itr[5] = 3;
xx = itree[iter[jj]] = itree[1][3] = 1415
itr[10] = itree[iter[jj]]/100 - 10 = itree[1][3]/100 - 10 = (1415/100) - 10 = 4
iz = itree[iter[jj]]/100 = itree[1][3]/100 = (1415/100) = 14
itr[11] = xx - 100 * iz - 10 = 1415 - 100 * 14 - 10 = 5
j = j + 2 = 12
itr[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11] = [1 1 2 2 3 1 5 2 3 4 5]

(Note: j = 12; nz = 15 therefore, we are still in Loop 2: iter = 1 and i = 3
and previous conditions hold, and l = l + 1 = 2)
nn = 2^l = 4; n1 = 2^(l+1) = 8; nz = 2^(l+2) - 1 = 15; j = n1 = 8
jj = itr[nn + l] = itr[4 + 2] = itr[6] = 1;
xx = itree[iter[jj]] = itree[1][1] = 1314
itr[12] = itree[iter[jj]]/100 - 10 = itree[1][1]/100 - 10 = (1314/100) - 10 = 3
iz = itree[iter[jj]]/100 = itree[1][1]/100 = (1314/100) = 13
itr[13] = xx - 100 * iz - 10 = 1314 - 100 * 13 - 10 = 4
j = j + 2 = 14
itr[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13] = [1 1 2 2 3 1 5 2 3 4 5 3 4]

(Note: j = 14; nz = 15 therefore, we are still in Loop 2: iter = 1 and i = 3
and previous conditions hold, and l = l + 1 = 3)
nn = 2^l = 4; n1 = 2^(l+1) = 8; nz = 2^(l+2) - 1 = 15; j = n1 = 8
jj = itr[nn + l] = itr[4 + 3] = itr[7] = 5;
xx = itree[iter[jj]] = itree[1][5] = 1215
itr[14] = itree[iter[jj]]/100 - 10 = itree[1][5]/100 - 10 = (1215/100) - 10 = 2
iz = itree[iter[jj]]/100 = itree[1][5]/100 = (1215/100) = 12
itr[15] = xx - 100 * iz - 10 = 1215 - 100 * 12 - 10 = 5
j = j + 2 = 16
itr[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15] = [1 1 2 2 3 1 5 2 3 4 5 3 4 2 5]
```

Note that the values of the array 'itr' are within the range of 1 and m-1.
