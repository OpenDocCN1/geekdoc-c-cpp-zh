
## Automatic generation of documentation using Doxygen

Doxygen is a freely available, widely used tool for generating documentation from annotated C++ sources. It generates hyperlinked output with the most common output formats being HTML (which can be converted into the CHM format used by the Microsoft Windows Help browser) and PDF. This appendix briefly reviews some of the main functionality of Doxygen used to generate the documentation of the C++ code accompanying this book.

All C++ source files for the code accompanying this book are annotated to some extent with C++ comments in the Doxygen format. Each file starts with a Doxygen comment block of the type

```cpp
/*\ \file Hello.cpp
 \brief Hello world! program
 */
```

This is a multiline C++ comment, where the additional star in /* flags it as a Doxygen annotation. Doxygen keywords are prefaced by a backslash: The \file indicates that this comment block provides documentation for the source file Hello.cpp; the \brief keyword means that Doxygen will treat all that follows as a brief (as opposed to detailed) description, until it encounters an empty line or the end of the comment block. The initial comment block in Listing B.15 gives the brief description of the class GaussianHJM, followed by its detailed description. Doxygen recognises this comment block as pertaining to the class GaussianHJM, because it immediately precedes the class declaration. Brief descriptions can also be specified as one-line C++ comments using three forward slashes instead of the usual two, as for example for the member function ZCBOption() of GaussianHJM. Documentation for a member function can be placed in the header file declaring the class, or alternatively in the C++ source file where the function is implemented, in this case GaussianHJM.cpp. The implementation and annotating comments of GaussianHJM::ZCBOption() are reproduced in Listing B.2. The one-line comments starting with /// give brief descriptions for each preceding function argument. The detailed description of the function includes mathematical

1 Available at http://www.doxygen.org/download.html
2 Doxygen also supports a number of other programming languages, including C, Objective-C, C#, Java and Python.
3 The resulting output documentation can be found on the website for this book.
4 See e.g. Listing 1.1 in Chapter 1.
5 Found in GaussianHJM.hpp.

### Listing B.1: Initial comment block for the class GaussianHJM

```cpp
/** Class for a Gauss/Markov Heath/Jarrow/Morton (HJM) model.
 *
 * A particular instance of such a model is characterised by
 * a volatility function for the instantaneous forward rates
 * and by an initial term structure of interest rates.
 */
class GaussianHJM {
```

formulas, which are typeset in LATEX. The Doxygen keywords \f[ and \f] mimic the delimiters for displayed formulas (i.e.$$) in LATEX, and the Doxygen keyword \f$ mimics the LATEX delimiter $ for inline formulas.6 Lastly, the Doxygen keyword \sa adds a "See Also" section to the detailed description. Note that the mention of DeterministicAssetVol::FwdBondVol(), both in the detailed description and in the "See Also" section, is recognised by Doxygen as referring to a documented function, so a hyperlink to the documentation of said function is generated automatically.

### Listing B.2: The annotated function GaussianHJM::ZCBOption()

```cpp
/** Calculate the ("time zero") value of a zero coupon bond option.

In the Gaussian HJM model, the "time zero" prices of a call and
a put option on a zero coupon bond are given by the
Black/Scholes-type formula
\f[ C=B(0,T,2)N(h_1)-B(0,T,1)KN(h_2) \f] and
\f[ P=B(0,T,1)KN(h_2-B(0,T,2)N(-h_1) \f] with
\f[ h_{\{1,2\}}=\frac{1}{\sigma\sqrt{\ln[B(0,T,2)/\{B(0,T,1)K\}]}} \\
pa\frac{1}{2}\sigma^2\int_0^T\sigma^2(u,T)du \\
\{sigma^*(u,T_2)-sigma^*(u,T_1)\}du\} / \{sqrt(\int_0^T\{T_1\} \\
(sigma^*(u,T_2)-sigma^*(u,T_1)\}du\} \f]
The value of the integral
\f[ \int_0^T\sigma^2(u,T)du \f] depends on the choice of \f$\sigma\f$ and is therefore
passed through to DeterministicVol::FwdBondVol().
*/
double GaussianHJM::ZCBOption(
double T1, ///// Option expiry
double T2, ///// Maturity of the underlying bond
double K, ///// Exercise price
int sign /// 1 if call option (default), -1 if put option
) const
{
double vol = v->FwdBondVol(0.0,T1,T2);
double B1 = initialTS->operator()( T1);
double B2 = initialTS->operator()( T2);
double h1 = (log(B2/(K*B1)) + 0.5*vol*vol) / vol;
return sign * (B2*boost::math::cdf(N,sign*h1)
-K*B1*boost::math::cdf(N,sign*(h1-vol)));
}
```

## References

- **Abramowitz, M. and Stegun, I. A. (eds) (1964), Handbook of Mathematical Functions, National Bureau of Standards.**
- **Adams, K. J. and van Deventer, D. R. (1994), Fitting Yield Curves and Forward Rate Curves with Maximum Smoothness, The Journal of Fixed Income** 4(1), 52-62.
- **Arrow, K. (1964), The Role of Securities in the Optimal Allocation of Risk-Bearing, Review of Economic Studies** 31, 91-96.
- **Ash, R. B. and Doléans-Dade, C. A. (2000), Probability and Measure Theory**, 2nd edn, Harcourt Academic Press.
- **Bahra, B. (1997), Implied Risk-Neutral Probability Density Functions from Option Prices: Theory and Application**, Bank of England, working paper.
- **Bajeux-Besnainou, I. and Portait, R. (1997), The Numéraire Portfolio: A New Perspective in Financial Theory, The European Journal of Finance** 3(4), 291-309.
- **Barone-Adesi, G. and Whaley, R. E. (1987), Efficient Analytic Approximation of American Option Values, Journal of Finance** 42, 301-320.
- **Beaglehole, D. R. and Tenney, M. S. (1991), General Solutions of Some Interest Rate-Contingent Claim Pricing Equations, Journal of Fixed Income** 69-83.
- **Belomestny, D., Bender, C. and Schoenmakers, J. (2009), True Upper Bounds for Bermudan Products Via Non-Nested Monte Carlo, Mathematical Finance** 19(1), 53-71.
- **Bertsen, J., Espelid, T. O. and Genz, A. C. (1991), An Adaptive Algorithm for the Approximate Calculation of Multiple Integrals, ACM Transactions on Mathematical Software** 17(4), 437-451.
- **Black, F. (1976), The Pricing of Commodity Contracts, Journal of Financial Economics** 3, 167-179.
- **Black, F. and Karasinski, P. (1991), Bond and Option Pricing when Short Rates are Lognormal, Financial Analysts Journal** pp. 52-59.
- **Black, F. and Scholes, M. (1973), The Pricing of Options and Corporate Liabilities, Journal of Political Economy** 81(3), 637-654.
- **Black, F., Derman, E. and Toy, W. (1990), A One-Factor Model of Interest Rates and Its Application to Treasury Bond Options, Financial Analysts Journal** pp. 33-39.
- **Breeden, D. T. and Litzenberger, R. H. (1978), Prices of State-contingent Claims Implicit in Option Prices, Journal of Business** 51(4), 621-651.
- **Brennan, M. J. and Schwartz, E. S. (1977), Savings Bonds, Retractable Bonds and Callable Bonds, Journal of Financial Economics** pp. 67-88.
- **Brigo, D. and Mercurio, F. (2001), Interest Rate Models: Theory and Practice**, Springer-Verlag.
- **Brown, C. A. and Robinson, D. M. (2002), Skewness and Kurtosis Implied by Option Prices: A Correction, Journal of Financial Research** 25(2), 279-282.
- **Buchen, P. (2001). Image Options and the Road to Barriers, Risk pp. 127-130.**
- **Buchen, P. (2012). An Introduction to Exotic Option Pricing. Chapman & Hall/CRC Financial Mathematics Series, CRC Press.**
- **Buchen, P. and Konstandatos, O. (2005). A New Method of Pricing Lookback Options, Mathematical Finance 15(2), 245-259.**
- **Carr, P. and Choutens, W. (2007). Hedging under the Heston Model with Jump-to-Default, Courant Institute of Mathematical Sciences, working paper.**
- **Carrière, J. (1996). Valuation of Early-Exercise Price of Options Using Simulations and Nonparametric Regression. Insurance: Mathematics and Economics 19, 19-30.**
- **Chan, K., Karolyi, G., Longstaff, F. and Sanders, A. (1992). An Empirical Comparison of Alternative Models of the Short-Term Interest Rate, Journal of Finance 47, 1209-1227.**
- **Chiarella, C. and Nikitopoulos, C. S. (2003). A Class of Jump-Diffusion Bond Pricing Models within the HJM Framework with State Dependent Volatilities, Asia-Pacific Financial Markets 10(2-3), 57-127.**
- **Chiarella, C., Schlögl, E. and Nikitopoulos, C. (2007). A Markovian Defaultable Term Structure Model with State Dependent Volatilities, International Journal of Theoretical and Applied Finance 10(1), 155-202.**
- **Clewlow, L. and Strickland, C. (1998). Implementing Derivatives Models, John Wiley & Sons.**
- **Conze, A. and Viswanathan, R. (1991). Path Dependent Options: The Case of Lookback Options, The Journal of Finance 46(5), 1893-1907.**
- **Corrado, C. (2007). The Hidden Martingale Restriction in Gram-Charlier Option Prices, Journal of Futures Markets 27(6), 517-534.**
- **Corrado, C. and Su, T. (1996). Skewness and Kurtosis in S&P 500 Index Returns Implied by Option Prices, Journal of Financial Research 19(2), 175-02.**
- **Cox, J. C., Ingersoll, J. E. and Ross, S. A. (1985). A Theory of the Term Structure of Interest Rates, Econometrica 53(2), 385-407.**
- **Cox, J. C., Ross, S. A. and Rubinstein, M. (1979). Option Pricing: A Simplified Approach, Journal of Financial Economics 7, 229-263.**
- **Crank, J. and Nicolson, P. (1947). A Practical Method for Numerical Evaluation of Solutions of Partial Differential Equations of the Heat-Conduction Type, Proceedings of the Cambridge Philosophical Society 43, 50-67.**
- **Debreu, G. (1959). Theory of Value, John Wiley & Sons.**
- **Derman, E. and Kani, I. (1994). Riding on a Smile, Risk pp. 32-39.**
- **Derman, E. (1970). Efficient Capital Markets: A Review of Theory and Empirical Work, Journal of Finance 25(2), 383-417.**
- **Faure, H. (1982). Discrépance de suites associées à un système de numération (en dimension s). Acta Arithmetica 41, 337-351.**
- **Fügler, M. R. (2005). Arbitrage-Free Smoothing of the Implied Volatility Surface, Humboldt-Universität zu Berlin, SFB 649, working paper 2005-019.**
- **Frachot, A. (1994). Les modèles de la structure des taux, PhD thesis, Ecole Nationale de la Statistique et de l’Administration Economique (ENSAE).**
- **Frey, R. and Sommer, D. (1996). A Systematic Approach to Pricing and Hedging International Derivatives with Interest Rate Risk: Analysis of International Derivatives Under Stochastic Interest Rates, Applied Mathematical Finance 3(4), 295-317.**
