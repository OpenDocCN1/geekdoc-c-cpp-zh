
- **Indices Credit Default Swaps**: CDS indices are baskets of CDS and are usually comprised of 100 or 125 equally weighted single-name CDS.

- **Options on CDS**: An option to enter into a CDS contract in commonly referred to as a CDS swaption. The option holder is entitled, but not obligated, to pay (or receive) a premium for insurance against default. A *Payer option* is one in which the option holder may enter a contract paying an agreed upon premium, whereas a *Receiver option* is one in which the option holder may enter into a contract receiving the premium.

- **Options on Indices of CDS**: An option to enter into a CDS contract on an index.

- **Collateralized Debt Obligations**: An investment where cashflows from a set of underlying bonds, loans or CDS are re-packaged into different tranches or classes of an index loss distribution. For example, an equity tranche absorbs the first losses, caused by defaults, within an index, whereas the senior tranches have a significant buffer prior to experiencing any losses.

- **Credit ETF's**: Credit ETF's, such as HYG, JNK and LQD, usually consist of baskets of underlying cash bonds. Comparisons of these ETF's against similar indices of CDS are often of interest to market participants because of their natural relationship.

- **Mortgage Backed Securities**: Bonds, CDS or CDO's that are linked to an underlying pool of residential or commercial mortgages.

Bonds, CDS and ETF products are **linear instruments** and are therefore the simplest to model. The vast majority of the products that trade in credit markets trade over-the-counter, just as in rates markets. This means that the structures are highly customizable, but conversely in some cases are characterized by poorer liquidity and price transparency. This relative lack of liquidity, however, may create an opportunity for investors to harvest some sort of liquidity premia. That is, for investing in less liquid credit assets, and bearing the risk that they will be unable to unwind during times of stress, they may collect a premium. These types of liquidity or related risk premia are common in credit markets, and throughout the chapter we will highlight several examples.

While credit markets are often treated as a distinct asset class, their interconnection with equities has been of particular interest to researchers. As mentioned in chapter 1, the connected nature of these asset classes stems from the fact that they both share exposure to success or failure (default) of the same underlying firm. Their payoff structures vary greatly, as does their claim on the underlying assets, however, at heart they are both exposed to the same underlying source of risk. Many investment firms have tried to use this underlying link between the two asset classes to try to build relative value models between them. For example, one might look to credit markets for a signal about future equity prices, or vice versa.

The main participants in credit markets are corporations and government entities, who use the credit market as a source to raise capital via debt issuance, as well as banks, hedge funds, asset managers, and other entities looking to neutralize their credit risk. Hedge funds may use credit markets as a venue for expressing their macroeconomic views, instrumenting relative value structures or harvesting what they deem to be well rewarded risk premia.

In this text our goal is to provide the reader with an overview of the main concepts relevant to credit models, detailing the most common instruments traded, along with the most popular modeling techniques. Additionally, in section 14.13 we attempt to view the credit markets through the lens of an investor, and show how the various components and instruments can be used to construct risk premia and relative value structures. Many of the idiosyncratic details specific to credit market, including the conventions and settlement procedures are intentionally skipped over in our treatment. Instead, we focus on building the readers underlying intuition and tool set. O'Kane [144] has an entire book dedicated to these details, in addition to many of the models introduced in this text for those interested.

## 14.2 MODELING DEFAULT RISK: HAZARD RATE MODELS

Pricing instruments subject to default risk, such as defaultable bonds, and CDS, requires modeling default events for the underlying assets. This will also be true for the derivatives based on underlying assets with default risk that we discuss in this chapter, such as options on CDS. To incorporate defaults into our models requires a new piece of mathematical machinery.

The standard approach to incorporating default risk is via reduced form models that assume default events occur when a company jumps into default. That is, we treat the transition to default as a jump process and model the probability that this transition occurs over time. This approach provides some mathematical convenience as it enables us to model default using exponential distributions and Poisson processes. In practice, default occurs when a company can no longer meet its financial obligations. In that case, they may be required to file for bankruptcy. Additionally, they may have debt obligations that they are unable to meet, requiring them to miss a coupon payment or work with their debtors to restructure their debt. Traditionally, when we model default risk we use a single overarching definition of default, and do not account for the subtle technical details of default.

1 That said, this is an important issue when trading these contracts as in some cases missing a coupon may constitute default whereas in others a bankruptcy declaration may be required

Merton postulated that firms will default when the value of their debt exceeds the value of the firm's assets [135]. This creates a situation where default happens once a certain default barrier is crossed. This approach to default modeling is explored in more detail in 14.11.

When modeling default risk, we will rely on what is called a hazard rate approach where we assume times to default follow an exponential distribution. The theory behind the exponential distribution was introduced in the text's supplementary materials, where we saw that it can be used to measure the time between events in a Poisson process. In the context of default risk, we assume default can only happen once. That is, once the company defaults it no longer exists and thus cannot default again. As we detail in the supplementary materials, the PDF and CDF of an exponential distribution can be expressed in terms of a firm's time to default:

$$f(t; \lambda) = \lambda e^{-\lambda t} \quad (14.1)$$
$$F(t; \lambda) = 1 - e^{-\lambda t} \quad (14.2)$$

where \( t \) is a default time, and \( \lambda \) is a parameter of the exponential distribution.

In this framework we can see that the probability of default in a given interval is defined by \( f(t; \lambda) \) and is a function of \( \lambda \), which we refer to as the default intensity or hazard rate. As we increase the hazard rate, defaults will occur more frequently. Similarly, \( F(t; \lambda) \) tells us the probability of a default happening prior to a given time, \( t \). While this quantity is of interest, in practice we will be more interested in finding the probability of default in a given interval, which can be calculated using (14.1), conditional on the entity not having default previously. As such, of particular interest will be the probability default does not occur prior to time \( t \). We will refer to this as the entity's survival probability, and can express it as one minus the CDF defined in (14.2):

$$Q(0, t) = 1 - F(t; \lambda) \quad (14.3)$$
$$Q(0, t) = e^{-\lambda t} \quad (14.4)$$

where \( Q(0, t) \) is the survival probability of a given entity until time \( t \).

This survival probability will be a fundamental tool in credit modeling, as we will use this quantity to discount all cashflows that are conditional on the firm not defaulting.

As the reader may have noticed, when formulated in this way, the structure of a default model is similar in structure to how discount factors and forward rates were modeled when constructing a yield curve. Recall that a discount factor can be written as:

$$D(0, T) = \exp(-\int_0^T f_r dr) \quad (14.5)$$

Analogously, we define a hazard rate, or default intensity, \( \lambda \) and define an entity's survival probability to be:

$$Q(0, T) = \exp(-\int_0^T \lambda_r dr) \quad (14.6)$$

where it should be noted that in (14.6) we have generalized to the case where \( \lambda_r \) is no longer constant but instead is a function of time. A commonly used assumption in real-world applications is that the hazard rate, \( \lambda \), is piecewise constant. The instantaneous forward rate, \( f_r \) above is analogous to the instantaneous default intensity,
