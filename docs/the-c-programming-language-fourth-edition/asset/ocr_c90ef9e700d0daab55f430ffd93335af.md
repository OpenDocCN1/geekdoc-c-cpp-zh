bs[i]
The ith bit of bs

bs.test(i)
The ith bit of bs; throw out_of_range if i is not in [0:bs.size()) bs&=bs2

Bitwise and
bs|=bs2
Bitwise or
bs^=bs2
Bitwise exclusive or

# 980 Memory and
Resources
Chapter 34
bitset<N> Operations (continued) (§iso.20.5)

bs<<=n
Logical left shift (fill with zeros)

bs>>=n
Logical right shift (fill with zeros)

bs.set()
Set every bit of bs to 1

bs.set(i,v) bs[i]=v