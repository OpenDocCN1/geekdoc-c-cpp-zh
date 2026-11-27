+   • Parkinson: Parkinson attempted to improve on traditional close-to-close volatility calculations by incorporating information about the High and Low prices obtained over a given period [148]. In doing this, Parkinson incorporated additional information about how volatile the asset was within the period. Periods with a large difference between the High and Low, for example indicate a large amount of intra-day volatility. Periods with similar values for the High and the Low, in contrast, indicate calm, less volatile intra-day trading. The Parkinson volatility estimator can be written as:

\(\sigma_P = \sqrt{\frac{N}{4T \ln 2} \sum_{i=1}^T \ln \left( \frac{H_i}{L_i} \right)^2}\) (18.19)

As we can see, instead of relying on the volatility of close-to-close price movements, in a Parkinson's estimator we instead use the intraday range, as specified by the high and the low, to estimate volatility.

+   • Garmin-Klass: Garmin-Klass suggested using information about the High, Low, Open and Close for an asset to improve its volatility estimate [79]. This is an extension of the Parkinson estimator in that it incorporates the intraday range, via the high and the low, as well as the close-to-open volatility. This is an important extension because markets tend to trade a significant amount of the daily volume around the open and the close. Therefore, it is natural to want to capture information about these points when estimating volatility. The Garmin-Klass estimator for volatility can be written as:

\(\sigma_{GK} = \sqrt{\frac{N}{n} \sum \left[ \frac{1}{2} \left( \log \frac{H_i}{L_i} \right)^2 - (2 \log 2 - 1) \left( \log \frac{C_i}{O_i} \right)^2 \right]}\) (18.20)

Many more such range based volatility models exist, such as Yang-Zhang [202] and Rogers-Satchell [168]. The details of these models are omitted here for brevity, however, interested readers can consult [121] for more information.

# 18.2.5 Mean-Reverting Volatility Models: GARCH

Two of the more common patterns that market participants observe in volatility data are clustering and mean-reversion. Volatility clustering refers to the fact that periods of high volatility are usually followed by subsequent periods of high volatility. Mean reversion then refers to the fact that after these high volatility periods volatility tends to normalize. One way to think about this is that volatility tends to spike around exogenous shocks, and these exogenous shocks tend to keep volatility high for some time, but eventually subside, leading to an inevitable mean-reversion. This has led many market participants to want to incorporate these phenomena into their volatility models, and one way to do this is via GARCH models. GARCH