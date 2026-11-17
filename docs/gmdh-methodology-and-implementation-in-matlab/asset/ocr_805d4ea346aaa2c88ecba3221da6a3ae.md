```
xx = floor(itree(iter,j));
itr(j) = floor(itree(iter,j)/100-10); %reconstruction
iz = floor(itree(iter,j)/100);
itr(j+1) = floor(xx -100*iz - 10); %reconstruction
j = j + 2;
if (j>m) Break;
else
l = l + 1;
end
end %while q==0 [II]
```

```
if (iter==1) break end
iter = iter - 1;
l = l + 1;
end %while r=0 [I]
X==---==
```

%Step 2: Extract coefficients in 'tree' using information in 'itr'

```
iter = it;
nz = (pow(2,double(iter-1)));
nzz = nz;
nl = (pow(2,double(iter)));
for j=1:nz
    wk=0:nz % initialize
    j1 = 0; wk(n);
    jj2 = itr(nl);
    jj2 = itr(nl);
    jj3 = itr(nl+1);
    wk = wk(tree(1,jj1+1)+ tree(1,jj1,2)*zz(jj2) +
    tree(1,jj1,3)*zz(jj3)...
    + tree(1,jj1,4)*power(zz(jj2),2) +
    tree(1,jj1,5)*power(zz(jj3),2) ...
    + tree(1,jj1,6)*zz(jj2)*zz(jj3);
    work(j) = wk;
    nz = nz + 1;
    nl = nl + 2;
end
iter = iter - 1;
if (iter ==0)
    yy = work(1);
    iter = it;
end
i = 2;
q=0;
```