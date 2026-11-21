square of the distance between them. The time step for the simulation is set to 100,000 seconds to simulate the movement of the planet over time.

The updated position and velocity are printed with high precision, using get_str() to output the values with full accuracy.

# Sample Program: Arbitrary Precision in Financial Calculations

While the above example focuses on scientific computing, arbitrary precision arithmetic is also essential in financial applications where accuracy is critical. For example, in high-frequency trading systems or large-scale financial simulations, even small rounding errors can lead to significant financial losses. Following is an example where arbitrary precision arithmetic is used to calculate compound interest over a long period with very high precision:

```
#include

#include

int main() {
    // Initialize arbitrary precision floating-point numbers for financial calculations

mpf_class principal("10000.0", 256); // Initial principal of $10,000

mpf_class rate("0.05", 256); // Annual interest rate of 5%
```