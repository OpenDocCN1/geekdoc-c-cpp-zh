# 19.2 COMMON RISK MEASURES

Most risk metrics by necessity focus on defined risks. That is, they focus on risks that have presented themselves in the data in some form. When thinking about risk, we are trying to understand a complex multi-dimensional distribution. Therefore, any attempt to summarize it into a single or set of characteristics is bound to be somewhat limiting. Nevertheless, these simplified metrics can help make the problem of risk management more tractable, and can help integrate risk management into an investment process, for example by helping a fund to set a desired overall risk level, or to size its individual trades. These metrics range from simple volatility calculations to more complex VaR and CVaR calculations.

The following list highlights some of the more common risk metrics used in practice.

+   - **Volatility**: Standard deviation of returns. A higher volatility clearly coincides with higher portfolio risk.
+   - **Downside Deviation**: Standard deviation of returns only on downside movements. These calculations might be used to account for differences in the distribution of positive and negative returns, and provide further emphasis on losses which are most relevant from a risk perspective.
+   - **VaR**: Value at Risk provides the maximum loss at a given confidence level.
+   - **CVaR**: The expectation of returns conditional on breaching a given VaR threshold.
+   - **Extreme Loss / Stress Test Scenarios**: Pre-defined adverse shocks to the portfolio. These may be motivated by historical periods of market stress, or may be motivated by shocking underlying macroeconomic variables. The creation of stress tests and extreme loss scenarios is often subjective, although banks are subject to certain well-defined stress tests.

In the remainder of this section, we discuss several of these metrics in more detail.

# 19.2.1 Portfolio Value at Risk

As we detailed in chapter 17, one commonly used tail risk measure is value at risk. It is not without faults as a risk measure, for example, as we detailed in chapter 17 it has some unappealing mathematical properties². Nonetheless it can be a useful measure for monitoring the tail risk in a portfolio and has natural applications to risk management. In particular, funds, and sell-side trading desks often size their portfolios at least in part based on an expected VaR. A 95% daily VaR, of $1 million, for example, would tell us that we should only exceed $ 1 million in losses approximately 5% of the time, or once a month. This type of rough guardrail can be helpful for setting higher level limits, and also making sure individual strategies aren’t sized such that their potential losses are too big.