```
bs.reset()
Set every bit of bs to 0
bs.reset(i) b[i]=0;
bs.flip() bs[i]="bs[i] for every bit in bs
bs.flip(i) bs[i]=~bs[i]
bs2="bs
Make complement set: bs2=bs, bs2.flip()
bs2=bs<<n
Make left-shifted set: bs2=bs, bs2<<=n
bs2=bs>>n
Make right-shifted set: bs2=bs, bs2>>=n
bs3=bs&bs2
Bitwise and: bs3[i]=bs[i]&bs2[i] for each bit in bs
bs3=bs|bs2
Bitwise or: bs3[i]=bs[i]|bs2[i] for each bit in bs
bs3=bs^bs2
Bitwise exclusive or: bs3[i]=bs[i]^bs2[i] for each bit in bs
is>>bs
Read from is into bs; is is an istream
os<<bs
```