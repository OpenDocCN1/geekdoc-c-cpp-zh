```
CRETCOAL = 1*(1-RR) / (1-X) ;
CRETNG = 0.5*(1-RR) / (1-X) ;
CRETOIL = 0.7*(1-RR) / (1-X) ;

X = 0.25 ;
RR = 0.9 ;
```

```
!Energy balances for sources (assuming no excess energy from all sources) ;
FS1+ FS1RET = 200;
FS2+ FS2RET = 250;
FS3+ FS3RET = 150;
FS4+ FS4RET = 600;
FS5+ FS5RET = 400;
FS6+ FS6RET = 250;
FS7+ FS7RET = 300;
FS8+ FS8RET = 400;
FS9+ FS9RET = 200;
FS10+ FS10RET = 250;
```

```
!Plant(s) to be selected for retrofit;
200*(1 - X) * B1 = FRET1 ;
250*(1 - X) * B2 = FRET2 ;
150*(1 - X) * B3 = FRET3 ;
600*(1 - X) * B4 = FRET4 ;
500*(1 - X) * B5 = FRET5 ;
250*(1 - X) * B6 = FRET6 ;
300*(1 - X) * B7 = FRET7 ;
400*(1 - X) * B8 = FRET8 ;
200*(1 - X) * B9 = FRET9 ;
250*(1 - X) * B10 = FRET10 ;
```

```
FS1*(1-B1) + FS1RET*B1 = 200;
FS2*(1-B2) + FS2RET*B2 = 250;
FS3*(1-B3) + FS3RET*B3 = 150;
FS4*(1-B4) + FS4RET*B4 = 600;
FS5*(1-B5) + FS5RET*B5 = 500;
FS6*(1-B6) + FS6RET*B6 = 250;
FS7*(1-B7) + FS7RET*B7 = 300;
FS8*(1-B8) + FS8RET*B8 = 400;
FS9*(1-B9) + FS9RET*B9 = 200;
FS10*(1-B10) + FS10RET*B10 = 250;
```

```
!To define binary variables;
@bin(B1) ; @bin(B2) ; @bin(B3) ; @bin(B4) ; @bin(B5) ;
@bin(B6) ; @bin(B7) ; @bin(B8) ; @bin(B9) ; @bin(B10) ;
```

```
End
```