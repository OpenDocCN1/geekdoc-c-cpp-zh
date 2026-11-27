
a higher spread, however, must bear the risk of difficulty unwinding the single-names in certain market conditions. Hedge funds, and other institutions may try to take advantage of this basis by buying protection on the side of the trade with the tighter spread (usually the index) and selling protection on the side of the trade with the wider spread (generally the single-names). This provides investors with theoretically offsetting risks while harvesting the spread differential. This spread differential, however, is generally not appealing in absolute terms. As a result, leverage is applied, introducing the possibility that the investor could be stopped out of their trade at a significant loss by a large margin call.

### 14.7.4 Credit Indices in Practice: Extracting IG & HY Index Hazard Rates

In this section we leverage the CDS bootstrapping coding example in the supplementary repository in order to extract the most recent hazard rates for the current on-the-run High Yield (HY) and Investment Grade (IG) credit indices. In doing this, we first found the following quoted par CDS spreads for the indices respectively:

| Tenor | IG Spread (BPS) | HY Spread (BPS) |
| :--- | :--- | :--- |
| 3y | 31 | 212 |
| 5y | 51 | 293 |
| 7y | 70.5 | 319 |
| 10y | 90 | 366 |

The resulting term structure of these hazard rates, found using our bootstrapping algorithm, for both HY and IG is shown in the chart below:

![](img/4b80eed2aec45e14a32c7bb728dac10f_419_0.png)

Here we can see that both hazard rate curves are upward sloping, implying that as time progresses the default intensity is likely to increase. This is a commonly observed phenomenon when spreads are low, as they are currently. This low level of spreads is further evidenced by the corresponding low hazard rates, both for HY and IG. Lastly, we find that the hazard rates for HY are considerably higher than their IG counterparts, which is intuitive because of the riskier nature of HY credits.

## 14.8 MARKET IMPLIED VS EMPIRICAL DEFAULT PROBABILITIES

So far, in this chapter we have developed a methodology for extracting hazard rates, and the ensuing default probabilities from a set of market instruments such as bonds or CDS. It should be emphasized that the default probabilities that we extract from the market are risk-neutral default probabilities. That is, these probabilities are extracted using risk-free discount rates and are based on hedging and replication arguments. Said differently, they are not a direct forecast of what defaults will actually happen. Instead, they only reveal the probabilities that are currently implied by the market. This is analogous to the difference between risk-neutral and physical probabilities we explored in chapter 12.

Essentially, the market implied default probabilities that we have taught the reader to extract, may, very conceivably, embed a risk premia for investors willing to bear the risk of default. In fact, empirically, this appears to be the case as market implied default rates tend to exceed empirical default rates by a significant margin. Even more striking, we often see market implied default rates in some index products⁶ that exceed even the realized default rates that we experienced in the height of the financial crisis. This would seem to provide strong evidence of a well-rewarded risk premia for investors who are willing to bear default risk in credit markets.

While this may be true, and the presence of a premium in default rates has some satisfactory motivations in behavioral finance, a note of caution is also necessary. In particular, defaults tend to occur in times of market stress, and it is therefore plausible that investors would value cashflows in these states more, placing a premium on them relative to cashflows in other states of the world. Although this argument has solid economic footing, one challenge is the difficulty determining the likelihood of rare events. Said differently, because defaults are rare, only a small sample of historical defaults are available to analyze. This creates a great deal of error in our estimates of default probabilities and implies they are quite noisy. To see the intuition behind this, let’s assume that default is a three standard deviation event and consider an algorithm that uses Monte Carlo simulation to estimate the probability. In order to estimate this quantity accurately would require many, many draws: far more than the market has provided for investors. This means that, an alternative and more pessimistic view of the gap between market implied and empirical default probabilities is simply that the historical dataset isn’t sufficient for the probabilities to have converged, which, if true, would imply that the gap between them is less likely to persist going forward.

## 14.9 OPTIONS ON CDS & CDX INDICES

Up until now the products that we have covered in credit markets have had linear payoffs. Modeling them required a new set of tools, as we had to incorporate the possibility of a jump into default, however the payoffs have been linear. As we have seen throughout the book, this makes replication arguments significantly less complex and means a stochastic model is not required to value the products. Credit markets also consist of a robust set of option structures, both on CDS and indices. These products are over-the-counter agreements with dealers playing the role of an intermediary, and provide an investor with the right, but not the obligation to buy (or sell) protection on a single-name or index at a specified time, for a specified spread. In this section we examine both types of option structures, starting with options on a single CDS and the proceeding to those on indices. We will see some similarity between these options and the rate swaptions we detailed in chapter 13, most notably the use of an annuity measure. One unique feature of these options, however, is the possibility of a default occurring between the time the contract is initiated and the expiry of the option.

### 14.9.1 Options on CDS

An option on a CDS (CDS Swaption) provides the buyer of the option the right, but not the obligation to enter into a CDS contract at a future time. Payer swaptions are options that enable the buyer to enter into a contract where they pay a contractual spread, specified as the strike spread, in exchange for protection. Receiver swaptions, conversely, are options that enable the holder to enter into a contract receiving the spread. This nomenclature matches that of swaptions in interest rate markets, as in both cases the option is defined in terms of whether the fixed leg is being paid or received. In the case of options on CDS, a payer option is equivalent to an option to be long protection, whereas a receiver option is equivalent to an option to be short protection.

As mentioned above, an important feature of CDS options is that default for the entity may occur prior to option expiry. If this happens, then the entity would no longer exist, as default can only happen once. There are two approaches for handling this potential default event:

- Knockout Options: Options that cancel should default occur prior to option expiry.
- Non-Knockout Options: Options that don't cancel should default occur prior to option expiry. In this case, an option holder who has the right to buy protection on the underlying that has defaulted will exercise and then can immediately receive a lump sum payment.

This feature is only relevant for options that are long protection (payers) as an investor would not exercise their short protection option if default occurs. Therefore, receiver swaptions are unaffected by this potential default prior to expiry. For a payer, we can think of a non-knockout swaption as a knockout option plus additional protection that we receive during the options life. This additional protection is referred to as front-end protection, or FEP. The relationship between the two types of payer swaptions can be written as:

Payer(Non-KO) = Payer(KO) + FEP (14.27)

FEP = (1 - R)D(0, t) (1 - Q(0, t)) (14.28)

where the second line defines the value of the front-end protection component. It includes the payment conditional on default, 1 - R, as well as the cumulative default probability within the interval (1 - Q(0, t)). Additionally, a discount factor is applied to compute the present value of the protection. Because of the relationship between the two types of options, and the relative ease of calculating the front-end protection, we can focus on pricing knockout payer swaptions in lieu of their non-knockout counterparts.

Along these lines, to proceed let's consider a payer knockout swaption with strike spread K. At expiry, the value of the CDS that can be exercised into can be expressed as:

(S(t) - K) x RiskyAnnuity(t, t, T) (14.29)

where S(t) is the market spread of the CDS at the option's expiry, t. Similarly, the payoff for a receiver option, if exercised will be:

(K - S(t)) x RiskyAnnuity(t, t, T) (14.30)

Clearly, an option holder will only exercise if the quantities in (14.29) and (14.30) respectively are positive. Using this we can define the typical risk-neutral pricing formula for payer and receiver swaptions, respectively as:

V_pay = E[1_{\tau>t} Z(0, t) (S(t) - K)^+ x RiskyAnnuity(t, t, T)] (14.31)
V_rec = E[1_{\tau>t} Z(0, t) (K - S(t))^+ x RiskyAnnuity(t, t, T)] (14.32)

where the term 1_{\tau>t} is defined as an indicator function that is equal to 1 if the default time \tau is greater than the option expiry, t and 0 otherwise. This term is introduced due to the knockout assumption of our swaption. That is, it ensures that the swaption will not be exercised if default happens prior to expiry.

This will turn out to be an inconvenient pricing formula for pricing CDS options. In particular, we will want to proceed by assuming that the spread process, S(t) evolves according to a stochastic process, such as the Black-Scholes dynamics. The risky annuity quantity, however, in the above equations is also theoretically stochastic which creates a significant challenge. Thankfully, we can simplify the pricing equation by changing our numeraire, as we did with interest rate swaptions. The full details of this change of numeraire are beyond the scope of this book, however, interested
