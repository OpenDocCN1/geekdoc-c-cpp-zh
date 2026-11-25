
so the normalised state prices

$$\bar{p}_{n,j} := \frac{\pi_{n,j}}{B(t_0, t_n)}$$ (3.53)

can be interpreted as probabilities and we can write

$$X(t_0) = B(t_0, t_n) \sum_{j=0}^n \bar{p}_{n,j} X_j(t, n)$$ $$\Leftrightarrow \frac{X(t_0)}{B(t_0, t_n)} = E_{t_n} \left[ \frac{X(t_n)}{B(t_n, t_n)} \right]$$

where the expectation \(E_{t_n}[\cdot]\) is taken under the probabilities \(\bar{p}_{n,j}\), which are the risk-neutral probabilities associated with taking the zero coupon bond maturing in \(t_n\) as the numeraire. Since asset prices divided by a zero coupon bond price are forward prices, one also refers to the probabilities \(\bar{p}_{n,j}\) as probabilities under the *time \(t_n\) forward measure*. Implicitly, this way of simplifying the calculation was already used in the construction of the binomial lattice framework, i.e. (3.48) is nothing other than

$$B(t_0, t_{i+1}) = \sum_{j=0}^i \pi_{i,j} B_j(t_i, t_{i+1}) = B(t_0, t_i) E_{t_i} [B(t_i, t_{i+1})]$$ (3.54)

## 3.5.2 Concrete models

The first arbitrage-free term structure model to appear in the literature was Ho and Lee (1986). In this model, the risk-neutral transition probabilities are set exogenous and are constant in time and states. Moving from one time step to the next, all zero coupon bonds are perturbed in the same way around their (one-step) forward value, i.e. set

$$B_{j+1}(t_{i+1}, t_{i+1}) = \frac{B_j(t_i, t_{i+1})}{B_j(t_i, t_{i+1})} \psi(l - i)$$ (3.55)

$$B_j(t_{i+1}, t_{i+1}) = \frac{B_j(t_i, t_{i+1})}{B_j(t_i, t_{i+1})} \psi^*(l - i)$$ (3.56)

with

$$\psi(k) = \frac{1}{p + (1 - p)\delta^k}$$ (3.57)

$$\psi^*(k) = \frac{\delta^k}{p + (1 - p)\delta^k} = \psi(k)\delta^k$$ (3.58)

where \(\delta > 0\) is an additional model parameter; the further \(\delta\) departs from 1, the greater the resulting volatility of bond prices and interest rates. Note that the choice of the perturbation function \(\psi\) and \(\psi^*\) ensures that

\(B_j(t_i, t_{i+1}) = B_j(t_i, t_{i+1})(p B_{j+1}(t_{i+1}, t_{i+1}) + (1-p) B_j(t_{i+1}, t_{i+1}))\) (3.59)

Thus the model is arbitrage free by construction and satisfies the constraint (3.48). However, the particular bond price dynamics postulated in (3.55)-(3.58) permit zero coupon bond prices greater than 1 (and thus negative interest rates).18 The model also lacks flexibility in that it does not allow for time-dependent volatilities, which are needed in order to calibrate to at-the-money caplet prices observed in the market.19

Independently of each other, Black, Derman and Toy (1990) and Sandmann and Sondermann (1989, 1991) proposed a binomial term structure model, which does not generate negative interest rates and can easily be adapted to time-dependent volatilities. This is the model defined and implemented in TS.binomial.hpp and TS.binomial.cpp20 Again, the risk-neutral transition probabilities are set exogenously and typically (though not necessarily) constant in time and states — our implementation simply sets them to \(p = 0.5\). As an exogenous risk measure the local standard deviation (volatility) \(\sigma_{i,j}\) of the logarithmic single-period interest rate is specified.21 For node \(j\) at time \(t_i\), we therefore have

\(\sigma_{i,j}^2 = \text{Var}[\ln r_{i+1, .} | r_{i,j}] = p_{i,j}(1-p_{i,j}) \left( \ln \frac{r_{i+1,j+1}}{r_{i+1,j}} \right)^2\)
\(\Leftrightarrow r_{i+1,j+1} = r_{i+1,j} \exp \left\{ \frac{\sigma_{i,j}}{\sqrt{p_{i,j}(1-p_{i,j})}} \right\} > r_{i+1,j}\)

Thus all possible realisations of the single-period rate at time \(t_{i+1}\) can be expressed in terms of the lowest possible rate \(r_{i+1,0}\):

\(r_{i+1,j} = r_{i+1,0} \prod_{k=0}^{j-1} \exp \left\{ \frac{\sigma_{i,k}}{\sqrt{p_{i,k}(1-p_{i,k})}} \right\} \quad \forall 1 \le j \le i+1\) (3.60)

In our implementation, with \(\sigma\) time-, but not state-dependent, this simplifies to

\(r_{i+1,j} = r_{i+1,0} \exp \left\{ \frac{j \sigma(t_i)}{\sqrt{p(1-p)}} \right\}\) (3.61)

```
class TSBinomialLatticeNode {
private:
    double Q; //< State price of this node
    //< as viewed from the initial node.
    double r; //< Short rate realisation in this node.
public:
    TSLoglinear* ts; //< Term structure realisation in this node.
    inline TSBinomialLatticeNode() {};
    inline double state_price() const { return Q; };
    inline double& state_price() { return Q; };
    inline double short_rate() const { return r; };
    inline double& short_rate() { return r; };
};
```

## Listing 3.3: The class TSBinomialLatticeNode

Substituting (3.60) or (3.61) into (3.48) when constructing the model by forward induction results in a one-dimensional fixed point problem to determine the lowest interest rate \(r_{i+1,0}\) such that the model price for \(B(t_0, t_{i+2})\) matches the observed market price. Expressing \(B(t_0, t_{i+2})\) in terms of \(r_{i+1,0}\), (3.48) becomes

\(B(t_0, t_{i+2}) = \sum_{j=0}^{i+1} \pi_{i+1,j} \left( 1 + (t_{i+2} - t_{i+1}) r_{i+1,0} \exp \left\{ \frac{j \sigma(t_i)}{\sqrt{p(1-p)}} \right\} \right)^{-1}\)

For \(r_{i+1,0} = 0\),

\(B(t_0, t_{i+2}) = \sum_{j=0}^{i+1} \pi_{i+1,j} B(t_0, t_{i+1})\)

and for \(r_{i+1,0} \to \infty\), \(B(t_0, t_{i+2})\) will tend to zero. Furthermore, \(B(t_0, t_{i+2})\) as given by (3.62) is monotonic in \(r_{i+1,0}\). Thus if the market \(B(t_0, t_{i+1}) > B(t_0, t_{i+2})\) (which follows if forward rates are positive) and \(B(t_0, t_{i+2}) > 0\) (which follows from the absence of arbitrage), then there is a unique \(r_{i+1,0} > 0\) such that the model price given by (3.62) matches the market price, and it can be found by a simple one-dimensional root search.

In the class `TSBinomialMethod`, the binomial lattice is represented as a

```
`std::vector<std::vector<TSBinomialLatticeNode*>>`
```

i.e. as a vector of pointers to vectors of node objects `TSBinomialLatticeNode`, given in Listing 3.3. Each node is characterised by its state price \(\pi_{ij}\) and the single-period interest rate \(r_{ij}\) in this node. The `TSBinomialMethod` constructor takes as arguments a reference to a `TermStructure` object representing the initial term structure of interest rates observed in the market, the volatility of the logarithmic single-period interest rates (either as a `double`, representing constant per annum volatility, or as an `Array` of doubles, with one volatility for each time period in the lattice), and lastly an `Array` of doubles representing the discretisation of the time line in the lattice. Note that there is no requirement for the time steps to be of equal length. The constructor first calls the private member function `allocateLength()`, which allocates the memory for the lattice nodes and initialises the first node (state price equal to 1 and single-period interest rate equal to the corresponding rate in the initial term structure). Subsequently, the constructor calls `createLattice()`, given in Listing 3.4, which constructs the model by inductively calculating the $r_{i,j}$ and $r_{i,j}$ as described above. Here, the root search to find the $r_{i+1,0}$ to satisfy (3.62) is implemented by applying the Rootsearch template described in Chapter 2 to the private member function `bond\_r(double r)`, which evaluates the right hand side of (3.62) for the “current period” for $r_{i+1,0} = r$. The `TSBinomialMethod` object uses the data member `current\_period` to keep track of the “current period” in the forward construction of the lattice. Calling `rs.solve()` on the Rootsearch instance `rs` returns the $r_{i+1,0}$, which sets the right hand side of (3.62) equal to the initial zero coupon bond price $B(t_0, t_{i+2})$.

Because the model allows for time-dependent volatilities, it can also be calibrated to a sequence of market prices of European interest rate derivatives, the payoff of which depends on the single-period interest rate. Typically, these will be at-the-money caplets.22 The member function `calibrate()` takes a std::vector of pointers to `TSEuropeanInstrument` objects as its argument and proceeds as follows. First, the calibration instruments are sorted with respect to increasing maturity. Then, the volatility calibration is conducted inductively, commencing with the shortest maturity: In a manner similar to the calibration of the model to the initial zero coupon bond prices, a root search is set up using the private member function `price\_current\_instrument(double setup)`. Given that the volatilities are already calibrated, say, up to time $t_i$, the maturity of the current instrument is $t_k > t_i$, the root search attempts to find a constant $\sigma$ such that if we set $\sigma(t_i) = \sigma$ for all $i \le l < k$, the model price of the instrument equals its market price. Note that the lattice `price\_current\_instrument()` at time $t_k$ (by calling `createLattice(i,k)` in `price\_current\_instrument()`) every time there is a change in $\sigma(t_i)$, $i \le l < k$.

The full set of zero coupon bond prices in each node, if required, must be calculated by backward induction as in equation (3.43). This is done by calling the public member function `rollbackTermstructures()` (which assigns pointers to valid `TermStructure` objects23 to the `ts` data member of each node.
