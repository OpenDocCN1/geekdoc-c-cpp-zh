we can think of a non-knockout swaption as a knockout option plus additional protection that we receive during the options life. This additional protection is referred to as front-end protection, or FEP. The relationship between the two types of payer swaptions can be written as:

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