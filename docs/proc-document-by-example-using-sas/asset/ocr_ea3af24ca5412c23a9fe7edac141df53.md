```
make phaseIsCostData;
make ClosedSites;
run;
quit;
```

```
proc document name=newtrial;
copy mylib.trial to ^ /levels=2;
run;
```

The output shows that the Level 3 directory, phaseIsSideEffects/scratchpad is not included in the document

newtrial.