
Solution. Program_15e.py lists the Python code for the Monte Carlo simulations. Figure 15.6(a) shows the result of 100 simulations of 3,700 spins, and the bankrolls against the number of spins of the roulette wheel. The number 3,700 is chosen, as this is the average number of spins required for the gambler to lose all of his bankroll. Figure 15.6(b) shows 1000 simulations of 1850 spins of the roulette wheel. There is clear convergence to the average bankroll reaching 5000 euros. Can you explain why?

```python
# Program_15e.py: Monte Carlo Simulation. European roulette.
# A gambler keeps betting on the ball landing on a red pocket.
import random
import matplotlib.pyplot as plt
def spin():
    pocket = random.randint(1,37)
    return pocket
def roulette(bankroll, wager, spins):
    Num_Spins = []
    balance = []
    # The first spin.
    num_spins = 1
    # Set maximum number of spins.
    while num_spins < spins:
    # Payout if ball lands on red.
    if (spin() % 2) == 0:
    # Add money to bankroll.
    bankroll = bankroll + wager
    # Increase number of spins.
    Num_Spins.append(num_spins)
    # Append the balance.
    balance.append(bankroll)
    # Gambler loses if ball lands in a black or green pocket.
    else:
    # Subtract the money from the bankroll.
    bankroll = bankroll - wager
    # Increase the number of spins.
    Num_Spins.append(num_spins)
    # Append the balance.
    balance.append(bankroll)
    num_spins = num_spins + 1
    plt.plot(Num_Spins , balance)
    final_balances.append(balance[-1])
    return(final_balances)
simulations = 1
#Create a list for calculating final funds.
final_balances = []
while simulations <= 100:
    end_balance = roulette(10000 , 100 , 3700)
    simulations = simulations + 1
plt.rcParams["font.size"] = "20"
plt.xlabel("Number of Spins of Roulette Wheel")
plt.ylabel("Bankroll (Euros)")
plt.show()
print("The player starts the game with 10,000 euros and ends with " \
+ str(sum(end_balance)/len(end_balance), "euros")
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_236_0.png)

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_236_1.png)

Figure 15.6 Monte Carlo simulations: (a) The bankrolls of 100 gamblers each betting on 3700 spins, where the gambler wagers 100 euros on each spin. In this case, the program shows that on average, the gambler would leave the casino with a small bankroll, or even go on to debt. Each time you run the simulation, you will get different answers. (b) As the number of simulations of 1850 spins of the roulette wheel goes large, one can clearly see that the average bankroll tends to 5000 euros. So on average, the gambler would expect to lose half of the bankroll after 1850 spins.

## EXERCISES

- 15.1 Find the data on the internet for carbon dioxide emissions per capita, and gross domestic product per capita, for USA, in the years 1960 to 2000, and perform a linear regression on that data. What can you conclude?

- 15.2 In finance, a bull market is where stock prices are rising, economic production is strong, inflation is low, and the employment rate is high. In contrast, a bear market is where stock prices are falling, the economy slows, and inflation and unemployment rise. A stagnant market is one in which the market neither grows nor shrinks. A simple transition matrix for a bull-bear-stagnant market system is given by:

  \( T = \begin{pmatrix} 0.9 & 0.075 & 0.025 \\ 0.15 & 0.8 & 0.05 \\ 0.25 & 0.25 & 0.5 \end{pmatrix} \).

  Plot a Markov chain directed graph for this system and determine the steady state. Use the initial state vector \( v_0 = [0.1, 0.1, 0.8] \), and plot the probabilities on a graph until the system converges to the steady state.

- 15.3 Analysis of variance (ANOVA) generalizes the student t-test and provides a test of whether two or more population means are equal. As with the t-test, certain conditions have to be met in order for the test results to be reliable. A one-way ANOVA has one independent variable. A pharmacology research laboratory monitors the concentrations of nitric oxide (NO) in rat plasma after a certain drug is administered, see Table 15.3. Research ANOVA on the web or read [8], and use Python to conduct a one-way ANOVA test on the data. Use scipy.stats.f_oneway and statsmodels to determine whether there is a significant change in the concentration of NO in rat plasma.

- 15.4 Run a Monte-Carlo simulation for the situation described in Example 15.4.1, to obtain a plot similar to Figure 15.6(b). What can you conclude?

## Table 15.3 Amount of nitric oxide in rat plasma \(\mu mol^{-1}\) after a drug is administered.

| Control (Placebo) | Drug A | Drug B | Drug C | Drug D |
|---|---|---|---|---|
| 83 | 21 | 52 | 49 | 13 |
| 90 | 63 | 26 | 66 | 69 |
| 50 | 66 | 77 | 80 | 22 |
| 75 | 50 | 56 | 14 | 38 |
| 112 | 54 | 44 | 102 | 55 |
| 49 | 89 | 89 | 41 | 42 |
| 139 | 66 | 104 | 83 | 84 |
| 60 | 89 | 41 | 89 | 44 |
| 101 | 85 | 89 | 71 | 43 |
| 81 | 40 | 41 | 89 | 31 |

Solutions to the Exercises may be found here:

https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

## FURTHER READING

- [1] Barbu, A. (2020). *Monte Carlo Methods*. Springer, New York.
- [2] Benton, D.J. (2018). *Monte Carlo Simulation: The Art of Random Process Characterization*. Independently published.
- [3] Bruce, P., Bruce, A. and Gedeck, P. (2020). *Practical Statistics for Data Scientists: 50+ Essential Concepts Using R and Python 2nd Ed.* O'Reilly Media, Sebastopol, CA.
- [4] Ciaburro, G. (2020). *Hands-On Simulation Modeling with Python: Develop simulation models to get accurate results and enhance decision-making processes*. Packt Publishing, Birmingham.
- [5] Coelho, J.P., Pinho, T.M. and Boaventura-Cunha, J. (2021). *Hidden Markov Models: Theory and Implementation using MATLAB*. CRC Press, Boca Raton, FL.
- [6] Frost, J. (2020). *Regression Analysis: An Intuitive Guide for using and Interpreting Linear Models*. Statistics by Jim Publishing.
- [7] Haslwanter, T. (2018). *An Introduction to Statistics with Python: With Applications in the Life Sciences*. Springer, New York.
- [8] Judd, C.M. McClelland, G.H. and Ryan, C.S. (2017). *Data Analysis: A Model Comparison Approach To Regression, ANOVA, and Beyond, 3rd Ed.* Routledge, Oxford.
- [9] Kanji, G.K. (2006). *100 Statistical Tests, 3rd Ed.* Independently Published.
- [10] Lewis, N.D. (2020). _100 Statistical Tests in R_. SGE Publications Ltd, Thousand Oaks, CA.
- [11] Meyn, S. and Tweedie, R.L. (2009). _Markov Chains and Stochastic Stability, 2nd Ed_. Cambridge University Press, Cambridge.
- [12] Montgomery, D.C., Peck, E.A. and Vining, G.G. (2012). _Introduction to Linear Regression Analysis, 5th Ed_. Wiley, New York.
- [13] Privault, N. (2018). _Understanding Markov Chains: Examples and Applications_. Springer, New York.
- [14] Ruminstein, R.Y. (2016). _Simulation and the Monte Carlo Method, 3rd Ed_. Wiley, New York.
- [15] Saha, A. (2015). _Doing Math with Python: Use Programming to Explore Algebra, Statistics, Calculus, and More!_ No Starch Press, San Francisco, CA.
- [16] Sander, D. (2017). _How To Play Roulette: The Ultimate Guide to Roulette Strategy, Rules and Roulette Systems for Greater Winnings_. CreateSpace Independent Publishing Platform, Scotts Valley, CA.
- [17] Sekhon, R. and Bloom, R. (2020). _Applied Finite Mathematics_. LibreTexts, Columbus, OH.

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_240_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## III

## Artificial Intelligence

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_242_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Brain Inspired Computing

Brain inspired computing is an invention by the author and his colleague, Jon Borresen. We applied for our first patent in 2010, which was granted in 2012 [15], and a second patent was granted in 2015 [16]. The idea is simple to describe, and the author has been delivering inspirational talks on the subject to local school children aged 11–18 since 2012, as part of Schools Liaison, Speakers for Schools and Widening Participation. The chapter is all about networks of coupled oscillators, for more general information, the reader is directed to the recent book by Rico Berner [1]. The chapter starts with a description of the complicated Hodgkin-Huxley model of a biological neuron, and introduces a simplified version known as the Fitzhugh-Nagumo (FN) model. In the next section, using the FN model, the binary oscillator half-adder is described. The half-adder is the basic component of all conventional logic computers. Next, an oscillator set reset flip-flop is described, which is used to store memory in computers, and has many other applications. The chapter ends with a description of the potential applications of the invention, and the progress of building commercial devices to-date.

The reader should note that brain inspired computing—using brain dynamics to build conventional computers, is the opposite of artificial intelligence (AI)—using conventional computers to simulate brain dynamics, however, understanding how biological neurons work is fundamentally important in AI.

### Aims and Objectives:

- To provide a brief history of modeling neurons.
- To review basic operations of neurons, including excitation and inhibition.
- To introduce threshold oscillator logic and memory.

At the end of the chapter, the reader should be able to

- model biological neurons;
- perform simple binary logic and memory operations using threshold oscillators;
- plot time series data to illustrate functionality;
- appreciate the potential applications of the invention.
