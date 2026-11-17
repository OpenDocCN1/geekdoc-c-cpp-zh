For-loop has been utilized in this step to read those components (training, validation, and testing). The code reads 168 data sets for training, 83 data sets for validation, and 84 data sets for testing. The code reads:

```
for i=1:168
atr(i,:)=ndata(i,:);
end
```

```
for i=169:251
aval(i-168,:)=ndata(i,:);
end
```

```
%
for i=252:length(ndata)
test(i-251,:)=ndata(i,:);
end
```

The data step is not finished yet. It is required that the user must “identify” the training input data and its target. The same goes for validation and testing. This step is crucial and needed by the code since the main program gmdhbuild.m utilizes it.

```
Ytr=atr(:,1);
Xtr=atr(:,2:9);
Xst=atest(:,2:9);
Yst=atest(:,1);
Yv=aval(:,1);
Xv=aval(:,2:9);
```

The next step is to call the GMDH's main function, which is gmdhbuild.m. The input parameters for this function can be obtained directly from the definition part of this function. The output of this function is the model and time.

```
[model, time] = gmdhbuild(Xtr, Ytr, 2, 0, 2, 0, 2, 1,
0.9, Xv, Yv,1);
```

The user can select the level of desired accuracy by setting it in gmdheq.m (in this example 3 has been selected).

```
gmdheq(model, 3);
```