required to raise a unit mass by a unit temperature. If c is constant over the range of temperatures being examined, the required heat \(\Delta H\) (in calories) can be calculated by

\(\Delta H = mc \ \Delta T\) (24.1)

where c has units of cal/(g · °C), m = mass (g), and \(\Delta T\) = change in temperature (°C). For example, the amount of heat required to raise 20 g of water from 5 to 10 °C is equal to

\(\Delta H = 20(1)(10 - 5) = 100 \text{ cal}\)

where the heat capacity of water is approximately 1 cal/(g · °C). Such a computation is adequate when \(\Delta T\) is small. However, for large ranges of temperature, the heat capacity is not constant and, in fact, varies as a function of temperature. For example, the heat capacity of a material could increase with temperature according to a relationship such as

\(c(T) = 0.132 + 1.56 \times 10^{-4}T + 2.64 \times 10^{-7}T^2\) (24.2)

In this instance you are asked to compute the heat required to raise 1000 g of this material from –100 to 200°C.

Solution. Equation (PT6.4) provides a way to calculate the average value of c(T):

\(\bar{c}(T) = \frac{\int_{T_1}^{T_2} c(T) \ dT}{T_2 - T_1}\) (24.3)

which can be substituted into Eq. (24.1) to yield

\(\Delta H = m \int_{T_1}^{T_2} c(T) \ dT\) (24.4)

where \(\Delta T = T_2 - T_1\). Now because, for the present case, c(T) is a simple quadratic, \(\Delta H\) can be determined analytically. Equation (24.2) is substituted into Eq. (24.4) and the result integrated to yield an exact value of \(\Delta H = 42,732 \text{ cal}\). It is useful and instructive to compare this result with the numerical methods developed in Chap. 21. To accomplish this, it is necessary to generate a table of values of c for various values of T:

| T, °C | c, cal/(g · °C) |
|---|---|
| -100 | 0.11904 |
| -50 | 0.12486 |
| 0 | 0.13200 |
| 50 | 0.14046 |
| 100 | 0.15024 |
| 150 | 0.16134 |
| 200 | 0.17376 |

These points can be used in conjunction with a six-segment Simpson's 1/3 rule to compute an integral estimate of 42,732. This result can be substituted into Eq. (24.4) to yield a value of \(\Delta H = 42,732 \text{ cal}\), which agrees exactly with the analytical solution. This exact agreement would occur no matter how many segments were used. This is to be expected because c is a quadratic function and Simpson's rule is exact for polynomials of the third order or less (see Sec. 21.2.1).