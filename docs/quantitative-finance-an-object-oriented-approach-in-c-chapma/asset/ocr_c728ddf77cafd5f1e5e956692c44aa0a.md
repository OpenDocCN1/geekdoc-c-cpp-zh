```
void rollback(int from,int to,
boost::function<double(double,const TermStructure &)> f)
```

to roll the payoff back through the lattice, with or without an early exercise condition, or alternatively

```
void rollback(int from)
```

to price path-independent payoffs directly using the state prices. The example program TSBinomialExample.cpp on the website for this book shows how to use these functions to price an interest rate floor, a barrier cap, a European and a Bermudan swaption.