or hazard rate, \(\lambda_r\). Mathematically speaking, we treat defaults as Poisson processes. The time between defaults then follows an exponential distribution, which will give us probability of default in some period equal to: \(\lambda_r Q(0, T)\).

In subsequent sections, we show how to apply a hazard rate model to pricing bonds and CDS in the presence of default risk, and then proceed to show how we can extract a set of default intensities, or hazard rates, from a set of market traded securities.

# 14.3 RISKY BOND

# 14.3.1 Modeling Risky Bonds

In the last chapter, we covered different types of bonds that are present in rates markets. A defining characteristic of these bonds was that their payments were guaranteed. That is, we assumed that the issuer of the bonds would not default, and therefore used risk-free discount rates in order to value the bonds. This assumption is certainly reasonable for US Treasuries, but is far less appropriate for Emerging market government entities or corporate bonds. For these bonds, lack of a willingness or ability of the issuer to repay meet its obligations, also known as default risk, will be a dominant risk factor in the instrument.

When pricing a risky or defaultable bond, we need to account for this possibility that the issuer will be unable or unwilling to re-pay a coupon or principal amount\(^2\). For these bonds, there is a non-trivial chance that the holder will not receive the promised coupons or principal payments. As a result, it is natural to expect investors to require a premium to invest in these securities and bear this risk. As one might expect, this premium might depend on many factors, most notably credit rating. Consequently, pricing a defaultable bond will require knowledge of the probability of an investor receiving each payment, which will depend on the firm's ability to meet its debt obligations. As mentioned in the previous section, these probabilities are generally referred to as survival probabilities.

Should default occur, bondholders may not lose their entire investment. Instead, they may be entitled to some residual claim on the firm's remaining assets. This quantity, known as the recovery amount for the bond, \(R\) is an important component of modeling credit securities, especially for firms with relatively large default probabilities. The amount that is recovered will depend on where the bond sits in the firm's capitalization structure, as well as a firm's debt profile. In some pockets of the markets, standard market conventions are used to determine the recovery when pricing credit instruments. As issuers get closer and closer to default, however, this quantity will be of greater interest to investors, and is a closely monitored value.

The presence of default events makes the distribution of underlying bond price bi-modal and we must handle the:

+   • Default Case

\(^2\)In practice it turns out that even the definition of default can be quite complex. For example, does it include a firm who restructures its debt.