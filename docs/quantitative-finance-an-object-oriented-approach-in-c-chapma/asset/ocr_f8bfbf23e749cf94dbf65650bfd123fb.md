```
void TSBinomialMethod::createLattice(int from,int to)
{
    int i;
    std::vector<TSBinomialallatticeMode>::iterator j,k;
    factor = exp(sgm/std::sqrt(p*(1-p)));
    double lowest_rate = node(0,0)->short_rate();
    boost::function<double (double)> f;
    // Define Functor for root search.
    f = boost::bind(std::mem_fun(&TSBinomialMethod::bond_r),this,_1);
    for (int i=from;i<to;i++) {
        // Calculate state prices for new nodes.
        double prev_part = 0.0;
        k = nodes[i+1]->begin();
        for (j=nodes[i]->begin();j!=nodes[i]->end();j++) {
            double new_part =
                (j)->state_price()/(1.0+d(i)*(*j)->short_rate());
            (*k)->state_price = (1.0-p)*prev_part + p*new_part;
            k++;
            prev_part = new_part;
        }
        (*k)->state_price = (1.0-p)*prev_part;
        // Calculate lowest interest rate.
        set_current_period(i+1);
        RootsBoost::function<double (double),double,double>
            rs(f,initial_ts(T(i+2)),lowest_rate,0.8,lowest_rate+0.4,0.0);
        double r = lowest_rate = rs.solve();
        // Set short rates.
        for (j=nodes[current_period]->begin();
            j!=nodes[current_period]->end();j++) {
            (*j)->short_rate() = r;
            r = rfactor(i);
        }
    }
}
```

Listing 3.4: Creating the binomial lattice for a term structure model.

The design of the interface routines for pricing contingent claims with TSBinomialMethod parallels that of BinomialLattice. We have the public member functions.

```
void applyPayoff(int i,
boost::function<double (const TermStructure&)> f)
```

where the payoff is calculated based on the term structures realised at time $t_i$, and

```
void rollback(int from,int to)
```

and

this could be replaced by any class derived from TermStructure, which can be constructed from zero coupon bond prices.