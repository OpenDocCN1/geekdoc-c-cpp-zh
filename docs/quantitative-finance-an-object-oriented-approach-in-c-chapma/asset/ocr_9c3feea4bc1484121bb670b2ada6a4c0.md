```
class GaussianHJM {
public:
// Constructor.
GaussianHJM(const DeterministicAssetVol& rw, TermStructure& init);
// Number of factors, i.e. dimension of the driving Brownian motion.
// Passed to the deterministic volatility function object
DeterministicVol& /
int factors() const;
// Access the volatility function.
const DeterministicAssetVol& volatilityFunction() const;
// Calculate a caplet bond price given the state variables.
// bond(const Array<double>&,>l& w&, double t, double tm) const;
// Initial zero coupon bond price for a given maturity.
double Passed through to the initial TermStructure object. */
double bond(const Array<double>& x, double t) const;
// Calculate the ("time zero") value of a zero coupon bond option.
double ZBOption(double T1, double T2, double K, int sign = 1) const;
// Calculate the ("time zero") value of a coupon bond option.
double CBOption(const Array<double>& lx, double tenor,
double strike, const Array<double>& weights,
double K, int sign = 1) const;
// Calculate the ("time zero") value of swaption.
double swaption(const Array<double>& lx, double tenor,
// <<< Swap tenor.
double K, int sign = 1) <<< Strike (fixed side) level.
int sign = 1 <<< 1 = receiver, -1 = payer.
// Calculate the ("time zero") value of a caplet.
double caplet(double mat, double delta, double K) const;
// Calculate the ("time zero") value of an equity option.
double option(const BlackScholes& S,
double K, double T, int sign = 1) const;
// Calculate the ("time zero") value of an FX option.
double FXOption(double X0, double T1, double K, const GaussianHJM& fxmodel,
// Swap netting
const DeterministicAssetVol& fvol, int sign = 1) const;
/* Swaps (reverse) the difference between the foreign and domestic floating
double DiffSwap(const Array<double>& lx, double T, const GaussianHJM& fmodel,
const DeterministicAssetVol& fvol, int sign = 1) const;
// Foreign caplet with payoff converted to domestic currency at a
guaranteed exchange rate X0. */
double QuantCaplet(const Array<double>& lx, double T, double delta, double lvl,
const GaussianHJM& fmodel,
const DeterministicAssetVol& fvol) const;
};
```

# Listing 8.3: Selected public member functions of the class GaussianHJM.

of GaussianEconomy. A particular instance of such a model is characterised by a volatility function for the instantaneous forward rates and by an initial term structure of interest rates, passed to the constructor of GaussianEconomy as pointers to instances of classes derived from DeterministicAssetVol and TermStructure, respectively. Listing 8.3 shows member functions of GaussianHJM implementing a selection of derivatives pricing functions.

The member function ZBOption() implements the closed form solution (8.40); see Listing 8.4. The key calculation is the variance of the logarithmic