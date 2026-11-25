
## Defining the quanto correction

$q(T) = \exp \left\{ \int_0^T (\bar{\sigma}_B(u,T) - \bar{\sigma}_B(u,T+\delta)) \right.$
$\left. (-\bar{\sigma}_B(u,T+\delta) + \sigma_B(u,T+\delta) - \sigma_X(u)) du \right\}$
(8.96)

and transforming \(\tilde{W}_{T+\delta}\) into \(W_{T+\delta}\) by the appropriate drift correction, (8.95) becomes

\(B(0,T+\delta)X_{0q}(T)\delta E_{T+\delta} \left[ \left[ \frac{\tilde{B}(0,T)}{\tilde{B}(0,T+\delta)} \right.\right.\)
\(\left.\left. \exp \left\{ \int_0^T (\bar{\sigma}_B(u,T) - \bar{\sigma}_B(u,T+\delta)) dW_{T+\delta}(u) \right.\right.\right.\)
\(\left.\left.\left. - \frac{1}{2} \int_0^T (\bar{\sigma}_B(u,T) - \bar{\sigma}_B(u,T+\delta))^2 du \right\} - \frac{1+\delta\tilde{\kappa}}{q(T)} \right]^+ \right]\)
\(= B(0,T+\delta)X_{0q}(T) \left( \frac{\tilde{B}(0,T)}{\tilde{B}(0,T+\delta)}\mathcal{N}(h_1) - \frac{1+\delta\tilde{\kappa}}{q(T)}\mathcal{N}(h_2) \right)\) (8.97)

with

\(h_{1,2} = \frac{\ln \left( \frac{\tilde{B}(0,T+\delta)}{\tilde{B}(0,T+\delta)} \frac{q(T+\delta)}{q(T)} \right) \pm \frac{1}{2} \int_0^T (\bar{\sigma}_B(u,T) - \bar{\sigma}_B(u,T+\delta))^2 du}{\int_0^T (\bar{\sigma}_B(u,T) - \bar{\sigma}_B(u,T+\delta))^2 du}\)

Note that the expectation in (8.97) resolves to a standard Black/Scholes call option formula on an "asset" with initial value \(B(0,T)/B(0,T+\delta)\), volatility \(\bar{\sigma}_B(u,T) - \bar{\sigma}_B(u,T+\delta)\), and a "zero" interest rate — this is how (8.97) is implemented in the function `QuantosCaplet()` .11

Furthermore, Gaussian HJM implements closed form valuation of a swap netting the difference between foreign and domestic floating interest rates paid on a domestic unit notional (a differential swap or diff swap) in the member function `DiffSwap()`. The swap is characterised by a tenor structure T of accrual periods \([T_i, T_{i+1})\), with time \(T_{i+1}\) cashflows of

\((T_{i+1} - T_i)(\bar{r}_a(T_i, T_{i+1}) - r_a(T_i, T_{i+1}))\)

The time \(T_0\) value of this cashflow is given by

\(\sum_{i=0}^{n-1} B(T_0, T_{i+1})(T_{i+1} - T_i) E_{T_{i+1}}[\bar{r}_a(T_i, T_{i+1}) - r_a(T_i, T_{i+1})]\)

As $r_a(T_i, T_{i+1})$ is martingale under the time $T_{i+1}$ forward measure, this equals

$$\sum_{i=0}^{n-1} B(T_0, T_{i+1})(T_{i+1} - T_i) \left( E_{T_{i+1}}[\tilde{r}_a(T_i, T_{i+1})] - f_a(T_0, T_i, T_{i+1}) \right)$$

Thus it remains to calculate the expectation of the foreign interest rate with simple compounding under the domestic time $T_{i+1}$ forward measure:

$$E_{T_{i+1}}[\tilde{r}_a(T_i, T_{i+1})] = \frac{1}{T_{i+1} - T_i} \left( E_{T_{i+1}}[\tilde{B}(T_i, T_{i+1})^{-1}] - 1 \right)$$

and we have

$$\begin{aligned} E_{T_{i+1}}[\tilde{B}(T_i, T_{i+1})^{-1}] \\ = E_{T_{i+1}} \left[ \frac{\tilde{B}(T_0, T_i)}{\tilde{B}(T_0, T_{i+1})} \exp \left\{ \int_{T_0}^{T_i} (\tilde{\sigma}_B(u, T_i) - \tilde{\sigma}_B(u, T_{i+1})) d\tilde{W}_{T_{i+1}}(u) \right. \right. \\ \left. \left. - \frac{1}{2} \int_{T_0}^{T_i} (\tilde{\sigma}_B(u, T_i) - \tilde{\sigma}_B(u, T_{i+1}))^2 du \right\} \right] \\ = \frac{\tilde{B}(T_0, T_i)}{\tilde{B}(T_0, T_{i+1})} E_{T_{i+1}} \left[ \exp \left\{ \int_{T_0}^{T_i} (\tilde{\sigma}_B(u, T_i) - \tilde{\sigma}_B(u, T_{i+1})) d\tilde{W}_{T_{i+1}}(u) \right. \right. \\ \left. \left. - \frac{1}{2} \int_{T_0}^{T_i} (\tilde{\sigma}_B(u, T_i) - \tilde{\sigma}_B(u, T_{i+1}))^2 du \right\} \right] \\ \exp \left\{ \int_{T_0}^{T_i} (\tilde{\sigma}_B(u, T_i) - \tilde{\sigma}_B(u, T_{i+1})) \right. \\ \left. (-\tilde{\sigma}_B(u, T_{i+1}) + \sigma_B(u, T_{i+1}) - \sigma_X(u)) du \right\} \\ = \frac{\tilde{B}(T_0, T_i)}{\tilde{B}(T_0, T_{i+1})} \exp \left\{ \int_{T_0}^{T_i} (\tilde{\sigma}_B(u, T_i) - \tilde{\sigma}_B(u, T_{i+1})) \right. \\ \left. (-\tilde{\sigma}_B(u, T_{i+1}) + \sigma_B(u, T_{i+1}) - \sigma_X(u)) du \right\} \end{aligned}$$

which again can be calculated via the virtual member functions bondvol-product() and bondbondvolproduct() of DeterministicAssetVol.

For a more general approach to closed form solutions, the M-Binary pricing formula discussed in Section 8.4.2 is also implemented. With the move to the multicurrency Gauss/Markov HJM setting, the only changes in the M-Binary pricing formula are in the covariance matrix $\Gamma$ of logarithmic asset prices and the vector $\vec{H}$ of the expectations of the logarithmic asset prices under the domestic time $T_M$ forward measure. Thus all that is necessary is to overload the constructor of the class MBinary already implemented in the context of Chapter 4. The constructor

```
GaussMarkovWorld world("worldBSF.csv");
Array<double,1> T(2);
T = 0.0, mat;
world.set_timeline(T);
int IFXIndex = world.set_reporting(1,-2);
int I2CIndex = world.set_reporting(0,-1,mat);
int IFZCIndex = world.set_reporting(1,-1,mat);
// Price option using MBinary
boost::shared_ptr<MBinaryPayoff>
A_IFXPayoff = MBinaryPayoff()
MBinaryPayoff(world.get_economies()[0]->initialTS,2,3,1));
boost::shared_ptr<MBinaryPayoff>
B_IFXPayoff(new
MBinaryPayoff(world.get_economies()[0]->initialTS,2,3,1));
// Price is Time = 0 option expiry
A_IFXPayoff->timeline = 0.0, mat;
A_IFXPayoff->index = FXIdx, I2CZIndex, IFZCZIndex,
1, 1, 1;
A_IFXPayoff->alpha = 1.1, 1;
A_IFXPayoff->S = 1.0;
A_IFXPayoff->A = 1.0, 1.0, -1.0;
A_IFXPayoff->sigma = strikeIFX;
A_IFXPayoff->timeline = 0.0, mat;
B_IFXPayoff->index = FXIdx, I2CZIndex, IFZCZIndex,
1, 1, 1;
B_IFXPayoff->alpha = 1.1, 1;
B_IFXPayoff->S = 1.0;
B_IFXPayoff->A = 1.0, 1.0, -1.0;
B_IFXPayoff->sigma = strikeIFX;
MBinary IFXPayoff(world, A_IFXPayoff);
WorldModel worldB = world;
worldB.set_numeraire(B_IFXPayoff);
double AIFXValue = A_IFXPayoff->price();
double BIFXValue = B_IFXPayoff->price();
double MBFCallIFX = AIFXValue - strikeIFX*BIFXValue;
cout << "MBF call intermediate maturity option closed form value using MBinary: ";
cout << "MBFCallIFX <end>";
```

Listing 8.6: Pricing an FX call option using M-Binaries.

```
MBinary(const GaussMarkovWorld& world,
MBinaryPayoff& xpayoff); (8.98)
```

calculates P and T according to (8.76) to (8.80), using the virtual member functions volproduct(), bondvolproduct() and bondbondvolproduct() of DeterministicAssetVol.

Suppose we wish to price an FX call option using M-Binaries. First, we construct an instance of GaussMarkovWorld. For simplicity, we use the constructor which takes the name of a CSV file as its argument:12

```
GaussMarkovWorld world("worldBSF.csv"); (8.99)
```

This particular input file on the website for this book constructs an instance of GaussMarkovWorld with two currencies, and one equity asset in each currency.

12 GaussMarkovWorld and its associated classes implement such a constructor. For an example of the CSV (comma separated values) input files, see the folder "CSV inputs" on the website for this book.

For an initial ("now") time 0 and a time horizon mat, we initialise the time line of our GaussMarkovWorld:

```
Array<double,1>
T(2);
T = 0.0, mat;
world.setTimeline(T);
```

The member function set_reporting() of GaussMarkovWorld adds an asset in our world to the list of "reportable assets." set_reporting() returns an integer, which is the unique identifying index of this asset in the list of reportable assets. As per the payoff specification (8.83), for the M-Binary representation we need the terminal forward exchange rate, so we call

```
int FXIdx = world.set_reporting(1,-2);
```

The first argument of set_reporting() is the integer index of the foreign currency, the second argument is the integer "asset index." This is defined such that if the asset index is non-negative, it is the integer index of an equity asset in the currency given by the first argument of set_reporting(); if the asset index is -2, it refers to the terminal forward exchange rate. If the asset index is -1, it refers to a zero coupon bond in the currency given by the first argument, and the maturity of this zero coupon bond is given by a third argument of set_reporting(). In the specification (8.83), we need the domestic and the foreign zero coupon bonds maturing at time mat = T, so we call

```
int IZCIndex = world.set_reporting(0,-1,mat);
int IFZCIndex = world.set_reporting(1,-1,mat);
```

The two parts of (8.83), i.e.

[Y_1(T_1)Y_4(T_1)Y_5^{-1}(T_1) - K]^+ =
Y_1(T_1)Y_4(T_1)Y_5^{-1}(T_1) \mathbb{I}_{\{\frac{Y_4(T_1)Y_5(T_1)}{Y_5(T_1)} > K\}} - K \mathbb{I}_{\{\frac{Y_4(T_1)Y_5(T_1)}{Y_5(T_1)} > K\}}

define two M-Binaries with payoff dimension 3 and exercise dimension 1, so we can proceed as in Listing 8.6, initialising these M-Binaries and calculating the value of the option by calling the member function price() and combining the results.

Tables 8.1 and 8.2 summarise the M-Binary inputs for the specifications (8.82) to (8.88). The example program MBinaryGaussianTest.cpp on the website calculates option prices for these payoff specifications using M-Binaries and alternatively by the member functions of GaussianHJM (where available). This program also prices the options by Monte Carlo simulation, which is discussed in the next section.

## 8.6 Monte Carlo simulation in the HJM framework

In the chosen model (i.e. Gauss/Markov HJM for the term structure(s) of interest rates, combined with lognormal exchange rates and equity prices), the distribution of the state variables (which we wish to simulate) is available in closed form. Given the state variables, the values for all other relevant
