```
thetam = NIntegrate[xp, {x, 0, xmax}];
top
caave = NIntegrate[cal[x]*p, {x, 0, xmax}];
top
cbave = NIntegrate[cb[x]*p, {x, 0, xmax}];
top
cdave = NIntegrate[cd[x]*p, {x, 0, xmax}];
top
conversion = 100(1 - caave);
selB = cbave / (caave + cbave + cdave);
selD = cdave / (caave + cbave + cdave);
{{top, thetam, conversion, selB, selD}}]
End[]
EndPackage[]
Global`rtdestrabd2`
Global`rtdestrabd2` Private`
Global`rtdestrabd2` Private`
rtdestrabd2[2, 1, 10, 1.5, 1., 25]
```

![](bbox=[0.25, 0.63, 0.75, 0.91])