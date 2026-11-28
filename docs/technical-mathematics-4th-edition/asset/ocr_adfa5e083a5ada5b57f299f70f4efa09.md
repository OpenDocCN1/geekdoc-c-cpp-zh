# EXPONENTIAL EQUATIONS

An exponential equation is any equation in which the variable is an exponent.

# STEPS FOR SOLVING EXPONENTIAL EQUATIONS

In solving an exponential equation, you should:

+   1. Use the properties of exponents to rewrite each side of the equation in terms of exponents with the same base.
+   2. Use the fact that \( x = b^y \) is equivalent to \( \log_b x = y \) to rewrite the equation.
+   3. Solve the resulting equation.

# EXAMPLE 12.22

Solve \( 3^x = 81 \).

SOLUTION Since \( 3^4 = 81 \) we know that \( x = 4 \). Now, let's see how we can solve this equation algebraically using techniques that we can use to solve more difficult problems.

To solve this equation, we will take the logarithm of both sides. We can use any base for the logarithm, but it is easiest to use one of the bases that is on a calculator. We will first use base 10 and then solve the same equation using base \( e \) to show that it will work either way:

```
3^x = 81
log 3^x = log 81
```

Since \( \log 3^x = x \log 3 \), we have

```
x log 3 = log 81
x = \frac{\log 81}{\log 3}
= 4
```

> NOTE Notice that \( \log 81 + \log 3 = \frac{\log 81}{\log 3} = 4 \) and that \( \frac{\log 81}{\log 3} = \log 81 - \log 3 \approx 1.431 \). Since \( 4 \neq 1.431 \), we see that \( \log 81 + \log 3 = \log 81 \neq \frac{\log 81}{\log 3} \).

Let's solve this same equation using natural logarithms:

```
3^x = 81
ln 3^x = ln 81       Take ln of both sides.
x ln 3 = ln 81      Use Property 3 of logs.
x = \frac{\ln 81}{\ln 3} = 4 Divide.
```