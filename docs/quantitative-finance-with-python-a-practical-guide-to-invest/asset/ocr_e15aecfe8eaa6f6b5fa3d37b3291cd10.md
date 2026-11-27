To see this, in the following equation we write the expression for the value of a leveraged ETF at time \( t \), as a function of the returns of the index, and its leverage ratio, \( \beta \):

\( L_t = L_0 \prod (1 + \beta r_i) \) (16.15)

\( \log \left( \frac{L_t}{L_0} \right) \approx \sum \left( \beta r_i - \frac{\beta^2}{2} r_i^2 \right) \) (16.16)

Note that in the second equation, we have taken the log of both sides, which enables us to turn the product into a sum, and leveraged the Taylor series approximation \( \log(1+x) \approx x + \frac{1}{2}x^2 \). If we were to do the analogous decomposition of the underlying asset at time \( t \), \( S_t \), we would have:

\( S_t = S_0 \prod (1 + r_i) \) (16.17)

\( \log \left( \frac{S_t}{S_0} \right) \approx \sum \left( r_i - \frac{1}{2} r_i^2 \right) \) (16.18)

\( \beta \log \left( \frac{S_t}{S_0} \right) \approx \beta \sum \left( r_i - \frac{1}{2} r_i^2 \right) \) (16.19)

Where in the last line we have multiplied by the leverage ratio, \( \beta \). If we then subtract (16.19) from (16.16), we can isolate the differences in properties of the leverage ETF vs. the underlying asset. Doing this yields:

\( \log \left( \frac{L_t}{L_0} \right) - \beta \log \left( \frac{S_t}{S_0} \right) \approx -\frac{\beta^2 - \beta}{2} \sum (r_i^2) \) (16.20)

Finally, solving for \( L_t \), the value of the leveraged ETF at time \( t \), we get:

\( L_t \approx L_0 \left( \frac{S_t}{S_0} \right)^\beta \exp \left( - \frac{\beta^2 - \beta}{2} V_t \right) \) (16.21)

where \( V_t = \sum (r_i^2) \) is the realized variance of the underlying asset \( S \) from time 0 to time \( t \). In this derivation we neglected terms such as the cost of borrow of the underlying asset, \( S \) and the funds expense ratio. These terms can be added easily within the same framework, however, and interested readers should consult [16] for more details.

Importantly, we can see that the leveraged ETF has a dependence on volatility. Further, the negative sign tells us that the higher the volatility, the lower the future price of the leveraged ETF, hence the term volatility decay. This is quite the unintended side effect of holding leveraged ETFs. Over long periods, as volatility accumulates, we should anticipate our positions in leveraged ETFs to lose money. We can also see from the equation that inverse ETFs suffer the most decay. For example, because of the structure of the \( \frac{\beta^2 - \beta}{2} \) term an ETF with \( \beta = -3 \) will decay more than a comparable ETF with \( \beta = 3 \). At first glance this decay is striking, and means that