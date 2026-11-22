![](bbox=[0.386, 0.063, 0.81, 0.292])

FIGURE 28.6
Plot of fit generated with the integral/least-squares approach.

[s(olve).], and the results are as in Fig. 28.5. As shown, the values in cells B3.B4 (k = 0.0915 and n = 1.044) minimize the sum of the squares of the residuals (SSR = 0.155) between the predicted and measured data. A plot of the fit along with the data is shown in Fig. 28.6.

# 28.2 PREDATOR-PREY MODELS AND CHAOS (CIVIL/ENVIRONMENTAL ENGINEERING)

Background. Environmental engineers deal with a variety of problems involving systems of nonlinear ordinary differential equations. In this section, we will focus on two of these applications. The first relates to the so-called predator-prey models that are used to study the cycling of nutrient and toxic pollutants in aquatic food chains and biological treatment systems. The second are equations derived from fluid dynamics that are used to simulate the atmosphere. Aside from their obvious application to weather prediction, such equations have also been used to study air pollution and global climate change.

Predator-prey models were developed independently in the early part of the twentieth century by the Italian mathematician Vito Volterra and the American biologist Alfred J. Lotka. These equations are commonly called Lotka-Volterra equations. The simplest example is the following pair of ODEs:

```
\frac{dx}{dt} = ax - bxy \quad (28.4)

\frac{dy}{dt} = -cy + dxy \quad (28.5)
```

where x and y = the number of prey and predators, respectively, a = the prey growth rate, c = the predator death rate, and b and d = the rate characterizing the effect of the predator-prey interaction on prey death and predator growth, respectively. The multiplicative terms (that is, those involving xy) are what make such equations nonlinear.