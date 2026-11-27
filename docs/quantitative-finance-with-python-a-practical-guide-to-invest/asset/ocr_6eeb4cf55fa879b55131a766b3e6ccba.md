$$C_T(k_j) = \frac{e^{-\alpha[\ln S_0 - \Delta k(\frac{j}{2} - (j-1))]}}{\pi} Re(y_j)$$ (9.67)

This formula gives us a vector of option prices, $C_T(k)$ that correspond to the strikes on our strike grid.

# 9.3.8 Strike Spacing Functions

So far, in the derivation of the FFT options pricing framework provided, we have focused on the following strike grid:

$$k_m = \beta + (m-1)\Delta k$$ (9.68)

$$\beta = \ln S_0 - \frac{\Delta k N}{2}$$ (9.69)

One attractive property of this specification is that it ensures that the at-the-money strike falls exactly on the strike grid. Note that we can find its place on the strike grid by setting $k_m = \ln S_0$ and solving for $m$. Doing this, we can see that the strike appears at the mid-point of the grid. At-the-money options are the most common and liquidly traded options, this is certainly a sensible baseline for our strike grid.

Under this grid, however, we can't guarantee that any other strikes will fall exactly on our grid. To extract prices for these strikes, then would require interpolation between the nearest strikes on the grid.

Alternatively, we could simply adjust our strike spacing grid. As an example, if we prefer a different strike is in the center of the strike grid, we could using the following:

$$\beta = \ln K^* - \frac{\Delta k N}{2},$$ (9.70)

where $K^*$ is the strike that we would like to appear on our grid.

More generally, we do have some control of how we setup the strike spacing grid but not complete control. Recall from (9.58) that the FFT algorithm has certain requirements. This means that the $(m-1)\Delta k$ term in our strike spacing grid will be required so that our grid is suitable for the FFT algorithm that we use. Our specification of $\beta$, however, is within our control and can be chosen so that it is most convenient for the problem we are trying to solve.

# 9.3.9 Interpolation of Option Prices

Regardless of the strike grid that we choose, and how we define $\beta$, we will only be able to guarantee a single strike appears exactly on the grid. This creates a bit of a conundrum as the main benefit of FFT is its ability to price many strikes very efficiently. If the majority of these strikes, however, are not the strikes that we are looking for, then this is not as big of a selling point.

In practice this leaves us with two choices: