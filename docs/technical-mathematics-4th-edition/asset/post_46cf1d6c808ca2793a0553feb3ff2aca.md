
(b) To find $(g \circ f)(x) = g(f(x)) = g(x - 2)$, we use the following table.

| $x$ | -2 | -1 | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|---|---|
| $f(x) = x - 2$ | -4 | -3 | -2 | -1 | 0 | 1 | 2 | 3 | 4 |
| $(g \circ f)(x) = g(x - 2)$ | | | -7 | 3 | 0 | -2 | 5 | 1 | -7 |

This table lists all possible values for $(g \circ f)(x)$. Notice that two of the cells in the table are empty. Why? Consider $x = -2$. It is in the domain of $f$ and $f(-2) = -4$. But $-4$ is not in the domain of $g$. The same argument can be made if $x = -1$. Since the domain of $f$ is not specified, we can assume it is all real numbers. In this case, the domain of $f$ actually is all real numbers. From the table, we see that the domain of $g \circ f$ is $\{0, 1, 2, 3, 4, 5, 6\}$, and the range of $g \circ f$ is $\{-7, -2, 0, 1, 3, 5\}$.

## EXAMPLE 4.34

If $f(x) = x^2$ and $g(x) = x - 4$, find (a) $(f \circ g)(x)$, (b) $(g \circ f)(x)$, (c) $(f \circ g)(5)$, and (d) $(g \circ f)(5)$.

### SOLUTIONS

- (a) $(f \circ g)(x) = f(g(x)) = f(x - 4) = (x - 4)^2$
- (b) $(g \circ f)(x) = g(f(x)) = g(x^2) = x^2 - 4$
- (c) $(f \circ g)(5) = (5 - 4)^2 = (1)^2 = 1$
- (d) $(g \circ f)(5) = 5^2 - 4 = 25 - 4 = 21$

Because the domains of both of these functions are the entire set of real numbers, the domains of both $f \circ g$ and $g \circ f$ are all real numbers.

NOTE Examples 4.34(c) and (d) show that in most cases $(f \circ g)(x) \neq (g \circ f)(x)$.

## EXAMPLE 4.35

If $f(x) = x^2 - 9$ and $g(x) = \sqrt{x + 4}$, then find (a) $(f \circ g)(x)$, (b) $(g \circ f)(x)$, (c) $(f \circ g)(2)$, (d) $(g \circ f)(2)$, and (e) the domains of $f \circ g$ and $g \circ f$.

### SOLUTIONS

- (a) $(f \circ g)(x) = f(g(x)) = f(\sqrt{x + 4}) = (\sqrt{x + 4})^2 - 9 = (x + 4) - 9 = x - 5$
- (b) $(g \circ f)(x) = g(f(x)) = g(x^2 - 9) = \sqrt{(x^2 - 9) + 4} = \sqrt{x^2 - 5}$
- (c) $(f \circ g)(2) = 2 - 5 = -3$
- (d) $(g \circ f)(2) = \sqrt{2^2 - 5} = \sqrt{-1}$, which is not a real number. Therefore, 2 is not in the domain of $g \circ f$.
- (e) The domain of $f$ is all real numbers and the domain of $g$ is all real numbers $x \ge -4$. The domain of $f \circ g$ will be all numbers $x \ge -4$. The domain of $g \circ f$ will be the real numbers $x$, where $f(x) \ge -4$ or where $x^2 - 9 \ge -4$. Simplifying this, we see that $x^2 \ge 5$, which further simplifies to $x \ge \sqrt{5}$ or $x \le -\sqrt{5}$.

## APPLICATION ENVIRONMENTAL SCIENCE

### EXAMPLE 4.36

An oil well in the Gulf of Mexico is leaking. There is no wind or current, so the oil is spreading on the water as a circle. At any time $t$, in minutes, after the leak began, the radius of the circular oil slick is $r = 12t$. If we know that the area of a circle of radius $r$ is $A = \pi r^2$, (a) find the function $A(t)$, the area of the oil slick as a function of $t$; (b) determine the area of the slick, 15 min after the leak began; and (c) determine the area of the slick, 1 h after it began.

### SOLUTIONS

- (a) We have $r(t) = 12t$ and $A(r) = \pi r^2$. Then $A(t) = (A \circ r)(t) = A(r(t)) = A(12t) = \pi(12t)^2 = 144\pi t^2 \, \text{m}^2$.
- (b) When $t = 15$ min, $A(15) = 144\pi(15^2) = 32\,400\pi \, \text{m}^2$.
- (c) When $t = 1$ h, we must use 1 h = 60 min, because $A(t)$ is for $t$ in minutes. $A(1 \, \text{h}) = A(60) = 144\pi(60^2) = 518\,400\pi \, \text{m}^2$.

## EXERCISE SET 4.2

Find the inverse of each of the functions or relations in Exercises 1–8.

- 1. $y = x - 5$
- 2. $y = x + 7$
- 3. $y = 2x - 8$
- 4. $y = 5x + 12$
- 5. $6y = 2x - 4$
- 6. $9y = 3x + 5$
- 7. $y^2 = x - 5$
- 8. $y = x^3 + 7$

In Exercises 9–20, let $f(x) = x + 3$ and let $g(x)$ be defined by the following table.

| $x$ | -3 | -2 | -1 | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|---|---|---|
| $g(x)$ | -10 | 5 | 0 | -1 | 5 | 1 | -10 | 7 |

Determine the following.

- 9. $(f + g)(x)$
- 10. $(f - g)(x)$
- 11. $(g - f)(x)$
- 12. $(fg)(x)$
- 13. $(f / g)(x)$
- 14. $(g / f)(x)$
- 15. $(f \circ g)(x)$
- 16. $(g \circ f)(x)$
- 17. The domain and range of $f$ and $g$
- 18. The domain and range of (a) $f + g$, (b) $f - g$, and (c) $fg$.
- 19. The domain and range of (a) $f/g$ and (b) $g / f$.
- 20. The domain and range of (a) $f \circ g$ and (b) $g \circ f$

In Exercises 21–38, let $f(x) = x^2 - 1$ and $g(x) = 3x + 5$. Determine the following.

- 21. $(f + g)(x)$
- 22. $(f + g)(4)$
- 23. $(f - g)(x)$
- 24. $(f - g)(4)$
- 25. $(g - f)(x)$
- 26. $(g - f)(5)$
- 27. $(fg)(x)$
- 28. $(fg)(5)$
- 29. $(f/g)(x)$
- 30. $(f/g)(-2)$
- 31. $(g/f)(x)$
- 32. $(g/f)(-2)$
- 33. The domains of $f$ and $g$
- 34. The domains of $f/g$ and $g/f$
- 35. $(f \circ g)(x)$
- 36. $(f \circ g)(-3)$
- 37. $(g \circ f)(x)$
- 38. $(g \circ f)(-3)$

In Exercises 39–56, let $f(x) = 3x - 1$ and $g(x) = 3x^2 + x$. Determine the following.

- 39. $(f + g)(x)$
- 40. $(f + g)(4)$
- 41. $(f - g)(x)$
- 42. $(f - g)(-2)$
- 43. $(g - f)(x)$
- 44. $(g - f)(-2)$
- 45. $(fg)(x)$
- 46. $(fg)(-1)$
- 47. $(f/g)(x)$
- 48. $(f/g)(-1)$
- 49. $(g/f)(x)$
- 50. $(g/f)(-1)$
- 51. $(f \circ g)(x)$
- 52. $(f \circ g)(5)$
- 53. $(g \circ f)(x)$
- 54. $(g \circ f)(5)$
- 55. The domains of $f$ and $g$
- 56. The domains of $f/g$ and $g/f$

In Exercises 57 and 58, use the given tabular values of $g(x)$ and $(f \circ g)(x)$ to determine values for $f(x)$.

- 57. The first two tables below represent the functions $g$ and $f \circ g$, respectively. Use the information in these tables to complete the table for $f$.

| $x$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| $g(x)$ | 3 | 5 | 8 | 5 | 7 | 2 | 6 |

| $x$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| $(f \circ g)(x)$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 |

| $x$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| $f(x)$ | | | | | | | |

- 58. The first two tables below represent the functions $f$ and $f \circ g$, respectively. Use the information in these tables to complete the table for $g$.

| $x$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| $f(x)$ | 4 | 5 | 8 | 5 | 7 | 2 | 6 |

| $x$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| $(f \circ g)(x)$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 |

| $x$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| $g(x)$ | | | | | | | |

### Solve Exercises 59–70.

- 59. **Business** The cost of manufacturing an item is the sum of the fixed costs and the variable costs. Fixed costs are the costs the business must meet just to stay in business, such as rent and insurance. Variable costs are the costs, such as material, labor, and lighting, of producing just one item. Suppose the fixed cost, in dollars, of manufacturing computer chips is $F(n) = \$7,500$/week and the variable cost is $15 per chip. (a) Find the cost function $C(n)$, in dollars, of manufacturing $n$ computer chips per week. (b) How much will it cost to manufacture 100 chips? (c) How much will it cost to manufacture 1,000 chips?
- 60. **Business** In manufacturing a certain product, a company must pay a set-up cost of $S(n) = 2,750,000 / n$ dollars, where $n$ is the number of units it produces in a production run, and with $1 \le n \le 25,000$. The fixed cost is $F(n) = \$12,500$/week and the variable cost is $8/item. (a) Determine the cost function, $C(n)$, of setting up and manufacturing $n$ items in a week. (b) What is the cost of manufacturing 100 items? (c) of manufacturing 1,000 items?
- 61. **Business** A company's profit is equal to the revenue it generates minus the cost of producing
