```
//// Calculate the implied volatility for a given price.
double BlackScholesAsset::
impliedVolatility(double price,double mat,double K,double r,
int sign) const
{
	/* Create function for Black/Scholes formula with only the
	volatility variable, all other inputs fixed. Volatility
	is represented as the integral over squared volatility
	over the life of the option. */
	boost::function<double> objective_function
	= boost::bind(&BlackScholesAsset::genericBlackScholes,
	this,(double)(xero+(+dividend)(mat))/(+dividend)(0.0)),
	(double)(K*exp(-mat*r)),_1,sign);
	// instantiate Roots class
	RootsBoost::function<double (double),double,double>
	rs(objective_function,price,0.3,0.2,1e-9);
	// Solve for volatility input
	double vol = rs.solve();
	// Return implied volatility as annualised volatility.
	return sqrt(vol/mat);
}
```

# Listing 6.1: Calculating Black/Scholes implied volatility

ticpants about the future, model calibration is forward looking, while model estimation is backward looking.

Given market prices for options on the same underlying asset with different maturities, one will typically obtain different implied volatilities for different maturities. Usually, this can still be reconciled with the Black/Scholes model if one allows for time-varying deterministic volatility, as for example in Theorem 4.7 in Chapter 4.³ This is called the term structure of volatility. Given market prices for options on the same underlying asset with different strikes, typically one will also obtain different implied volatilities. As the implied volatilities of options away from the money are often higher than those of at-the-money options, this is called the volatility smile. A term structure of volatility smiles yields the volatility surface. However, the volatility smile cannot be reconciled with the assumptions of the Black/Scholes model; the presence of the smile is an unequivocal statement by the market that the model is wrong,⁴ specifically its assumption that the underlying asset follows geometric Brownian motion and has a lognormal distribution for each time horizon.

Much research has gone into constructing models that better reflect option prices observed in the market, though to date none has achieved the dominance

³ An exception would be if the prices of short-term options are unusually high relative to long-term options, so as to imply a negative 'forward volatility'.
⁴ Nevertheless, in many practical situations the Black/Scholes model remains a useful approximation of reality.