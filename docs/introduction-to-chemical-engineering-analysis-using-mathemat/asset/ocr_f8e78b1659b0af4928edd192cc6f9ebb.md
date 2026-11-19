```
NIntegrate[c dye2a[t] a qex, {t, -100, 400}];
NIntegrate[c dye2b[t] b qex, {t, -100, 400}];
% + %%
NIntegrate[c dye[t] qex, {t, -100, 400}]
Show[p12b, p11]
```

9.81684
9.81399

![](bbox=[0.22, 0.35, 0.8, 0.66])

The tracer curves all overlap perfectly and the integrals are all approaching 10 after 400 time units. So the code is working and our derivations are verified. Now we can turn to a different case. Let's assume that the flows are not evenly split but that a is 2/3 and b is 1/3. Let us also take the volumes to be different, we will set V1 to 20 and V2 will be 80. (Recall that V1 and V2 have to sum to the same value as that of V in the one vessel case if we are to make valid comparisons.)