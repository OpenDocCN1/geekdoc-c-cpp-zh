# Selected cstdlib Functions (continued)

| Function | Details |
| :--- | :--- |
| `srand(m)` | **Header File:** cstdlib<br>**Description:** Accepts an unsigned `int` argument. The argument is used as a seed value to randomize the results of the `rand()` function.<br>**Example:**<br>`srand(m);` |

# Selected cmath Functions

| Function | Details |
| :--- | :--- |
| `abs(m)` | **Header File:** cmath<br>**Description:** Accepts an integer argument. Returns the absolute value of the argument as an integer.<br>**Example:**<br>`a = abs(m);` |
| `cos(m)` | **Header File:** cmath<br>**Description:** Accepts a `double` argument. Returns the cosine of the argument. The argument should be an angle expressed in radians. The return type is `double`.<br>**Example:**<br>`a = cos(m);` |
| `exp(m)` | **Header File:** cmath<br>**Description:** Accepts a `double` argument. Computes the exponential function of the argument, which is e^x. The return type is `double`.<br>**Example:**<br>`a = exp(m);` |
| `fmod(m, n)` | **Header File:** cmath<br>**Description:** Accepts two `double` arguments. Returns, as a `double`, the remainder of the first argument divided by the second argument. Works like the modulus operator, but the arguments are doubles. (The modulus operator only works with integers.) Take care not to pass zero as the second argument. Doing so would cause division by zero.<br>**Example:**<br>`a = fmod(m, n);` |