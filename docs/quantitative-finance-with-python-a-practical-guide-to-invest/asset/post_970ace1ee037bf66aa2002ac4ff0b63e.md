
readers should consult [144] for a more rigorous treatment. The following equations, however, outline the change of measure required to change from the standard risk-neutral measure to a measure defined by the risky annuity of the underlying credit:

```
V_{pay}(0) = Z(0,t)\mathbb{E}^Q[1_{\{\tau>t\}}(S(t_E) - K)^+ \times \text{RiskyAnnuity}(t,t,T)]
= \text{RiskyAnnuity}(0,t,T)\mathbb{E}^Q\left[\frac{Z(0,t)\text{RiskyAnnuity}(t,t,T)}{Z(t,T)\text{RiskyAnnuity}(0,t,T)}1_{\{\tau>t\}} \times (S(t) - K)^+\right]
= \text{RiskyAnnuity}(0,t,T)\mathbb{E}^{\mathbb{P}^*}[(S(t) - K)^+]
```

where RiskyAnnuity(0, t, T) is the value of an annuity subject to default from the option expiry, t to maturity of the CDS, T, viewed as of time 0. Further, the discount factor and risky annuity terms are assumed to be subsumed by the change of measure, or Radon-Nikodym derivative, \frac{d\mathbb{P}}{d\mathbb{Q}}. Importantly, this information is available today once we have bootstrapped the underlying CDS curve. Further, the quantity inside the expectation now has only one stochastic variable that we need to model, S(t). This means that, just as with interest rate swaptions, we can price CDS swaptions as martingales in their natural measure, which is defined by risky annuity. As a result, we can then proceed as we have in other options pricing formulas. That is, we can specify a stochastic model that we believe governs S(t). For example, we could suppose that S(t) follow a log-normal distribution and use the Black-Scholes model. This would lead to the following closed-form solution for swaption prices:

```
V_{pay} = \text{RiskyAnnuity}(0,t,T)(S(t)\Phi(d_1) - K\Phi(d_2))
V_{rec} = \text{RiskyAnnuity}(0,t,T)(K\Phi(-d_2) - S(t)\Phi(-d_1))
d_1 = \frac{\log(S(t)/K) + \frac{1}{2}\sigma^2 t}{\sigma\sqrt{t}}
d_2 = \frac{\log(S(t)/K) - \frac{1}{2}\sigma^2 t}{\sigma\sqrt{t}}
```

### 14.9.2 Options on Indices

Options also trade on CDX indices as well as single-name CDS. In fact, index options are far more liquid than their single-name counterparts and are commonly used as vehicles for hedging credit. This is largely due to their broad underlying credit exposure and also the attractive properties of options as hedging instruments. Pricing an index option is conceptually similar to pricing an option on a single-name CDS, however a few additional complications emerge:

- In practice all traded index options are structured as non-knockout options.
- This is further complicated by the fact that the front-end protection we saw previously is no longer a binary outcome in the case of an index. That is, a portion of the index may default.
- Indices trade at a fixed coupon C with a corresponding upfront payment rather than at a par spread as we assumed for CDS options.

Importantly, when we are pricing index options, we can no longer treat them as knockout swaptions and then add the front-end protection. Instead we need to value them as non-knockout options and handle the partial index defaults between option origination and expiry, which is more nuanced. O’Kane developed a model where these challenges were incorporated through an adjustment to the strike and forward CDS spread. Once these adjustments have been made, the problem of pricing an index swaption can be reduced to the principles that we saw in the previous section. That is, we can use the (risky) annuity measure and model the spread as a martingale according to the stochastic model of our choice. The details of these adjustments are omitted in this text, however, readers should refer to [144] for more details.

## 14.10 MODELING CORRELATION: CDOS

Collateralized debt obligations (CDOs) are another commonly traded derivative in credit markets. Like CDS and index swaptions, they are also non-linear products. CDOs are perhaps most well-known for causing instability in the financial system during the financial crisis [11]. This caused certain restrictions on these products, however there is still a sizable over-the-counter market where these products trade. The premise behind CDOs is to aggregate the cashflows and risks in a credit index, such as the CDX indices described earlier, and re-package the losses and cashflows to different investors according to a set of rules. This set of rules is referred to as a waterfall. It defines how received cashflows are allocated to different pieces of the CDO. These pieces are known as tranches. Each tranche may be characterized by different loss exposure due to different subordination levels, and may have different rights on any incoming cashflows.

There are two types of CDOs: funded and unfunded. Funded CDOs are linked to underlying cash instruments, such as mortgages or bonds. In contrast, unfunded CDOs are linked to a set of underlying synthetic instruments, most commonly CDS. In this section we focus on unfunded CDOs, which are characterized by simpler waterfall structures. The main feature of these CDOs is that the losses are packaged into different underlying tranches.

### 14.10.1 CDO Subordination Structure

A CDO tranche is defined by its attach and exhaust point. These points define when the losses of the index begin to be absorbed by the tranche (the attach point) and at what level of index loss is the tranche exhausted. As an example, a common mezzanine tranche structure is a 3-7% loss tranche which would have an attach point of 3% and an exhaust point of 7%. This tranche would begin to experience losses once the index loss exceeds 3% and would be fully exhausted once index losses hit 7%. If index losses reached, say 4%, then the loss in this tranche would be 4%-3% / 7%-3% = 25%. The following list highlights the different types of tranches that trade in a funded CDO:

- **Equity:** Equity tranches absorb the first losses in an index and are therefore the riskiest. They are characterized by attach points equal to zero. These tranches have the least subordination as they have no buffer to protect against losses. A common example of an equity tranche is a 0–3% tranche in IG or a 0–10% tranche in HY.
- **Mezzanine:** Mezzanine tranches are next to equity tranches in terms of subordination. Like equity tranches, they are exposed early losses in the index, however, they have a built-in buffer. A common example of a mezzanine tranche is a 3–7% tranche in IG or a 10–15% tranche in HY.
- **Senior:** A senior tranche sits above the mezzanine tranches on the subordination structures but below the final, super senior tranche. These tranches are characterized by a large buffer of losses before their tranche is attached. As an example, a senior tranche might be defined as 15–30%.
- **Super Senior:** Super senior tranches are the safest tranches as they are last to absorb any losses in the index. They are characterized by an exhaust point equal to 100%, which would correspond to all components of the index default with no recovery. A common example of a super senior tranche is a 30–100% tranche, meaning losses don’t accumulate until the index has experienced a 30% loss.

### 14.10.2 Mechanics of CDOs

CDOs can be thought of in a similar vein as CDS. That is, we are buying (or selling) insurance against a certain slice of losses in an index, in exchange for a periodic fixed payment. Tranches are also defined in terms of selling and buying protection, just like as we saw in the case of CDS. Clearly, the required fixed coupons will vary by tranche. For example, as the equity tranche has the highest default risk, it is natural that investors would demand a higher fixed coupon for selling protection on this index slice. At the other end of the spectrum, senior and super senior tranches are likely to pay a much smaller fixed coupon as the inherent default risk is significantly lower.

Aside from a few additional complications, the mechanics of CDOs are somewhat similar to the mechanics of credit default swaps. They consist of two legs: a premium or fee leg where a fixed coupon is paid periodically and a default leg where payments are made conditional on a default that is absorbed by the tranche. For each tranche, we will need to build a loss distribution and a survival probability curve in order to value the tranche.

Mathematically, if we define A as the tranche’s attach point and E as the tranche’s exhaust point, the losses in the tranche at time t, defined as L(t) can be written as the following function of index losses:

```
L(t, A, E) = \frac{(L(t) - A)^+ - (L(t) - E)^+}{E - A} \quad (14.38)
```
