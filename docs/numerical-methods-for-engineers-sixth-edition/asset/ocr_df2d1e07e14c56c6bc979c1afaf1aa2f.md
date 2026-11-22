into Eq. (23.2) to yield

\( f'(x_i) = \frac{f(x_{i+1}) - f(x_i)}{h} - \frac{f(x_{i+2}) - 2f(x_{i+1}) + f(x_i)}{2h^2} h + O(h^2) \)

or, by collecting terms,

\( f'(x_i) = \frac{-f(x_{i+2}) + 4f(x_{i+1}) - 3f(x_i)}{2h} + O(h^2) \) (23.5)

Notice that inclusion of the second-derivative term has improved the accuracy to \( O(h^2) \). Similar improved versions can be developed for the backward and centered formulas as well as for the approximations of the higher derivatives. The formulas are summarized in Figs. 23.1 through 23.3 along with all the results from Chap. 4. The following example illustrates the utility of these formulas for estimating derivatives.

# FIGURE 23.1

Forward finite-divided-difference formulas: two versions are presented for each derivative. The later version incorporates more terms of the Taylor series expansion and is, consequently, more accurate.

| Category | Formula | Error |
|---|---|---|
| First Derivative | \( f'(x_i) = \frac{f(x_{i+1}) - f(x_i)}{h} \) | \( O(h) \) |
| | \( f'(x_i) = \frac{-f(x_{i+2}) + 4f(x_{i+1}) - 3f(x_i)}{2h} \) | \( O(h^2) \) |
| Second Derivative | \( f''(x_i) = \frac{f(x_{i+2}) - 2f(x_{i+1}) + f(x_i)}{h^2} \) | \( O(h) \) |
| | \( f''(x_i) = \frac{-f(x_{i+3}) + 4f(x_{i+2}) - 5f(x_{i+1}) + 2f(x_i)}{h^2} \) | \( O(h^2) \) |
| Third Derivative | \( f'''(x_i) = \frac{f(x_{i+3}) - 3f(x_{i+2}) + 3f(x_{i+1}) - f(x_i)}{h^3} \) | \( O(h) \) |
| | \( f'''(x_i) = \frac{-3f(x_{i+4}) + 14f(x_{i+3}) - 24f(x_{i+2}) + 18f(x_{i+1}) - 5f(x_i)}{2h^3} \) | \( O(h^2) \) |
| Fourth Derivative | \( f^{(4)}(x_i) = \frac{f(x_{i+4}) - 4f(x_{i+3}) + 6f(x_{i+2}) - 4f(x_{i+1}) + f(x_i)}{h^4} \) | \( O(h) \) |
| | \( f^{(4)}(x_i) = \frac{-2f(x_{i+5}) + 11f(x_{i+4}) - 24f(x_{i+3}) + 26f(x_{i+2}) - 14f(x_{i+1}) + 3f(x_i)}{h^4} \) | \( O(h^2) \) |