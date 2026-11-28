# USING GRAPHS TO HELP VERIFY IDENTITIES

A graphing calculator, spreadsheet, or graphing software can also be used to prove or disprove an identity. With this technique you separately graph each side of the proposed identity over an interval that contains at least one complete period. If both graphs are identical, then you can conclude that the identity is true whenever the functions are defined. A major difficulty arises because neither calculators nor computers define the cot, sec, and csc functions.

# EXAMPLE 21.6

Use a graphing calculator to “prove” the identity sec² θ csc² θ = sec² θ + csc² θ.

SOLUTION We know that this identity is true because it is the same identity that we proved in Example 21.4. The graph of the left-hand side of this identity is shown in Figure 21.2a and the graph of the right-hand side is shown in Figure 21.2b. You can see that these two graphs are identical; hence this is a valid identity.

![](bbox=[0.153, 0.405, 0.375, 0.59])

![](bbox=[0.4, 0.405, 0.625, 0.59])

![](bbox=[0.665, 0.405, 0.9, 0.59])

> CAUTION In practice, when you graph the two sides of an identity, they both appear on the same screen. If you graph the second function using the calculator’s “thick” style, as in Figure 21.2c, you can easily see if the new graph completely traces over the first function.

# EXAMPLE 21.7

Use a spreadsheet to “prove” the identity sec² θ csc² θ = sec² θ + csc² θ.

SOLUTION We know that this identity is true because it is the same identity that we proved in Example 21.4. Let’s examine the graphs of the left- and right-hand sides. First, starting with Cell A2, enter 0 through 24 down Column A. This will be the multipliers for some fraction of π used in Column B. Enter =A2*pi( ) / 12 in Cell B2 and copy this down Column B (see Figure 21.3a). This gives us values between 0 and 2π, covering at least one period of the functions. In Cell C2, enter = (1 / (COS (B2 ) ^ 2) * (1 / (SIN (B2 ) ^ 2) and copy this formula down Column C.

![](bbox=[0.112, 0.775, 0.275, 0.915])