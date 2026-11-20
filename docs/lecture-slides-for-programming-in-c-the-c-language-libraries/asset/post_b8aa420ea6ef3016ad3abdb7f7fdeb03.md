
## Applications of Interval Arithmetic

- rounding error analysis in numerical algorithms
- filtered robust geometric predicates
- robustly finding intersection of curves and surfaces
- more robust root finding in ray tracing
- computing optimal solutions to geometric matching problems under bounded error
- finding polygonal approximations of implicit curves
- computer-assisted mathematical proofs

In real interval arithmetic, each value is represented as real interval:

\([a_1, a_2] = \{x \in \mathbb{R} \mid a_1 \le x \le a_2\}\)

addition, subtraction, and multiplication defined as:

\(A + B = \{a + b \mid a \in A \land b \in B\}\)
\(A - B = \{a - b \mid a \in A \land b \in B\}\)
\(A \cdot B = \{a \cdot b \mid a \in A \land b \in B\}\)

assuming division by interval containing 0 is not allowed, division defined as:

\(A / B = \{a / b \mid a \in A \land b \in B\}\)

- addition:

$$A + B = [a_1, a_2] + [b_1, b_2] = [a_1 + b_1, a_2 + b_2]$$

- negation:

$$-B = -[b_1, b_2] = [-b_2, -b_1]$$

- formula for negation follows from fact that:
  - $x \ge b_1 \Rightarrow -x \le -b_1$ and
  - $x \le b_2 \Rightarrow -x \ge -b_2$

- subtraction:

$$A - B = [a_1, a_2] - [b_1, b_2] = [a_1 - b_2, a_2 - b_1]$$

- formula for subtraction follows from combining addition and negation

## Multiplication and Division

- multiplication:

$A \cdot B = [a_1, a_2] \cdot [b_1, b_2] = [\min\{a_1 b_1, a_1 b_2, a_2 b_1, a_2 b_2\}, \max\{a_1 b_1, a_1 b_2, a_2 b_1, a_2 b_2\}]$

(e.g., $[a_1, a_2] \cdot [b_1, b_2] = [a_1 b_1, a_2 b_2]$ if $0 \le a_1 \le a_2$ and $0 \le b_1 \le b_2$)

- reciprocal (assuming division by interval containing 0 not allowed):

$1/B = 1/[b_1, b_2] = [1/b_2, 1/b_1]$

- formula for reciprocal follows from fact that, since $0 \notin [b_1, b_2]$,

$x \in [b_1, b_2], b_1, b_2$ all have same sign (implying $b_1 x > 0$ and $b_2 x > 0$) and consequently:

- $x \ge b_1 \Rightarrow \frac{x}{b_1 x} \ge \frac{b_1}{b_1 x} \Rightarrow 1/b_1 \ge 1/x \Rightarrow 1/x \le 1/b_1$

- $x \le b_2 \Rightarrow \frac{x}{b_2 x} \le \frac{b_2}{b_2 x} \Rightarrow 1/b_2 \le 1/x \Rightarrow 1/x \ge 1/b_2$

- division (assuming division by interval containing 0 not allowed):

$A/B = [a_1, a_2]/[b_1, b_2] = [\min\{a_1/b_1, a_1/b_2, a_2/b_1, a_2/b_2\}, \max\{a_1/b_1, a_1/b_2, a_2/b_1, a_2/b_2\}]$

- formula for division follows from fact that division is simply multiplication by reciprocal

- consider implications of allowing division by interval containing zero

- reciprocal, if \( 0 \in [b_1, b_2] \):

\( 1/B = 1/[b_1, b_2] = \left\{ \begin{array}{ll} (-\infty, 1/b_1] & b_1 \neq 0, b_2 = 0 \\ [1/b_2, +\infty) & b_1 = 0, b_2 \neq 0 \\ (-\infty, 1/b_1] \cup [1/b_2, +\infty) & b_1 \neq 0, b_2 \neq 0 \\ \emptyset & b_1 = b_2 = 0 \end{array} \right. \)

- thus, if division by interval containing 0 is allowed, result cannot always be represented by interval of form

\( [a_1, a_2] = \{x \in \mathbb{R} \mid a_1 \le x \le a_2\} \)

- in particular, arithmetic can yield result that corresponds to:
  - interval unbounded at one end
  - empty set
  - union of two separate intervals

to accommodate division by interval containing zero, represent sets of following forms:

$[a_1, a_2] = \{x \in \mathbb{R} \mid a_1 \le x \le a_2\}$
$[a_1, +\infty) = \{x \in \mathbb{R} \mid x \ge a_1\}$
$(-\infty, a_2] = \{x \in \mathbb{R} \mid x \le a_2\}$
$(-\infty, +\infty)$
$\emptyset$

for sake of simplicity, result of form $(-\infty, \beta_1] \cup [\beta_2, +\infty)$ (where $\beta_1 < \beta_2$) is mapped to $(-\infty, +\infty)$

in case of floating-point interval arithmetic, interval bounds are floating-point values

that is, represent intervals of following form, where F is set of machine-representable real numbers:

\([a_1, a_2] = \{x \in F \mid a_1 \le x \le a_2\}\)

since floating-point value can only represent finite number of real numbers, some real numbers cannot be represented exactly

when arithmetic operation performed, result must always be rounded to machine-representable value

processor typically allows for control over how rounding performed by supporting several rounding modes, such as:
- round to nearest
- round towards zero
- round upwards (i.e., towards \(+\infty\))
- round downwards (i.e., towards \(-\infty\))

- must ensure that rounding does not cause interval to no longer bracket result that would be obtained by (exact) real interval arithmetic
- need to select shortest interval that contains result that would be obtained from (exact) real interval arithmetic
- lower bound of result must be computed with rounding downwards
- upper bound of result must be computed with rounding upwards
- using rounding in this way ensures that resulting interval will bracket idealized (exact real) interval

$A + B = [a_1, a_2] + [b_1, b_2] = [a_1 \overset{\triangledown}{+} b_1, a_2 \overset{\triangle}{+} b_2]$

$A - B = [a_1, a_2] - [b_1, b_2] = [a_1 \overset{\triangledown}{-} b_2, a_2 \overset{\triangle}{-} b_1]$

$A \cdot B = [a_1, a_2] \cdot [b_1, b_2]$

| | $b_2 \le 0$ | $b_1 < 0 < b_2$ | $b_1 \ge 0$ |
|---|---|---|---|
| $a_2 \le 0$ | $[a_2 \overset{\triangledown}{\cdot} b_2, a_1 \overset{\triangle}{\cdot} b_1]$ | $[a_1 \overset{\triangledown}{\cdot} b_2, a_1 \overset{\triangle}{\cdot} b_1]$ | $[a_1 \overset{\triangledown}{\cdot} b_2, a_2 \overset{\triangle}{\cdot} b_1]$ |
| $a_1 < 0 < a_2$ | $[a_2 \overset{\triangledown}{\cdot} b_1, a_1 \overset{\triangle}{\cdot} b_1]$ | $[\min\{a_1 \overset{\triangledown}{\cdot} b_2, a_2 \overset{\triangledown}{\cdot} b_1\}, \max\{a_1 \overset{\triangle}{\cdot} b_1, a_2 \overset{\triangle}{\cdot} b_2\}]$ | $[a_1 \overset{\triangledown}{\cdot} b_2, a_2 \overset{\triangle}{\cdot} b_2]$ |
| $a_1 \ge 0$ | $[a_2 \overset{\triangledown}{\cdot} b_1, a_1 \overset{\triangle}{\cdot} b_2]$ | $[a_2 \overset{\triangledown}{\cdot} b_1, a_2 \overset{\triangle}{\cdot} b_2]$ | $[a_1 \overset{\triangledown}{\cdot} b_1, a_2 \overset{\triangle}{\cdot} b_2]$ |

$A/B = [a_1, a_2]/[b_1, b_2]$ where $0 \notin [b_1, b_2]$

| | $b_2 < 0$ | $b_1 > 0$ |
|---|---|---|
| $a_2 \le 0$ | $[a_2 \overset{\triangledown}{/} b_1, a_1 \overset{\triangle}{/} b_2]$ | $[a_1 \overset{\triangledown}{/} b_1, a_2 \overset{\triangle}{/} b_2]$ |
| $a_1 < 0 < a_2$ | $[a_2 \overset{\triangledown}{/} b_2, a_1 \overset{\triangle}{/} b_2]$ | $[a_1 \overset{\triangledown}{/} b_1, a_2 \overset{\triangle}{/} b_1]$ |
| $a_1 \ge 0$ | $[a_2 \overset{\triangledown}{/} b_2, a_1 \overset{\triangle}{/} b_1]$ | $[a_1 \overset{\triangledown}{/} b_2, a_2 \overset{\triangle}{/} b_1]$ |

- to accommodate division by intervals containing zero, represent intervals of form

[a_1, a_2] = \{x \in \mathbb{R} \mid a_1 \le x \le a_2\}
[a_1, +\infty) = \{x \in \mathbb{R} \mid x \ge a_1\}
(-\infty, a_2] = \{x \in \mathbb{R} \mid x \le a_2\}
(-\infty, +\infty)
\emptyset

- arithmetic operations as defined on subsequent slides

- if any operand is \emptyset, result of operation is also \emptyset

## A + B

| | \((-\infty, b_2]\) | \([b_1, b_2]\) | \([b_1, +\infty)\) | \((-\infty, +\infty)\) |
|---|---|---|---|---|
| \((-\infty, a_2]\) | \((-\infty, a_2 \overset{\triangle}{+} b_2]\) | \((-\infty, a_2 \overset{\triangle}{+} b_2]\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) |
| \([a_1, a_2]\) | \((-\infty, a_2 \overset{\triangle}{+} b_2]\) | \([a_1 \overset{\triangledown}{+} b_1, a_2 \overset{\triangle}{+} b_2]\) | \([a_1 \overset{\triangledown}{+} b_1, +\infty)\) | \((-\infty, +\infty)\) |
| \([a_1, +\infty)\) | \((-\infty, +\infty)\) | \([a_1 \overset{\triangledown}{+} b_1, +\infty)\) | \([a_1 \overset{\triangledown}{+} b_1, +\infty)\) | \((-\infty, +\infty)\) |
| \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) |

## A - B

| | \((-\infty, b_2]\) | \([b_1, b_2]\) | \([b_1, +\infty)\) | \((-\infty, +\infty)\) |
|---|---|---|---|---|
| \((-\infty, a_2]\) | \((-\infty, +\infty)\) | \((-\infty, a_2 \overset{\triangle}{-} b_1]\) | \((-\infty, a_2 \overset{\triangle}{-} b_1]\) | \((-\infty, +\infty)\) |
| \([a_1, a_2]\) | \([a_1 \overset{\triangledown}{-} b_2, +\infty)\) | \([a_1 \overset{\triangledown}{-} b_2, a_2 \overset{\triangle}{-} b_1]\) | \((-\infty, a_2 \overset{\triangle}{-} b_1]\) | \((-\infty, +\infty)\) |
| \([a_1, +\infty)\) | \([a_1 \overset{\triangledown}{-} b_2, +\infty)\) | \([a_1 \overset{\triangledown}{-} b_2, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) |
| \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) |
