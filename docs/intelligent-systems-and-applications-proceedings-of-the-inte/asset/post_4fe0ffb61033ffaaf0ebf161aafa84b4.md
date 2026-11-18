
- 4. Hash function - Wikipedia, the free encyclopedia, http://en.wikipedia.org/wiki/Hash_function
- 5. Imrak, U.; Mihajlov, S.; Suel, T., “Improved single-round protocols for remote file synchronization,” INFOCOM 2005. 24th Annual Joint Conference of the IEEE Computer and Communications Societies. Proceedings IEEE, vol. 3, no. , pp. 1665, 1676 vol. 3, 13-17 March 2005
- 6. Suel, T.; Noel, P.; Trendafilov, D., “Improved file synchronization techniques for maintaining large replicated collections over slow networks,” In Proc. of the Int. Conf. on Data Engineering, March 2004
- 7. Tridgell, A., “Efficient algorithms for sorting and synchronization,” PhD thesis. The Australian National University, February 1999
- 8. Tridgell, A.; MacKerras, P., “The rsync algorithm,” Technical Report TR-CS-96-05, Australian National University, June 1996
- 9. Teodosiu, D.; Bjorner, N.; Gurveich, Y.; Manasse, M.; Porkka, J., “Optimizing File Replication over Limited-Bandwidth Networks using Remote Differential Compression,” Technical Report MSR-TR-2006-157, Microsoft Research, Nov 2006
- 10. Comparison of file synchronization software - Wikipedia, the free encyclopedia, http://en.wikipedia.org/wiki/Comparison_of_file_synchronization_software
- 11. OPByte: Grysync rsync GUI interface frontend for Linux, Windows and Mac OS X, http://www.opbyte.it/grsync
- 12. CloudStore – Home, http://cloudstore.codewizards.co/latest-stable/index.html
- 13. W3Schools Online Web Tutorials, http://www.w3schools.com

## The payoff pattern of Nash Equilibria By a Change of Risk in 2 x 2 Simulation-Based Game

Yao-Hsien Lee¹ and Mei-Yu Lee²*

¹Department of Finance, Chung Hua University, HsinChu, Taiwan. hsien@chu.edu.tw
²Department of Applied Finance, Yuanpei University, HsinChu, Taiwan. mylee@gm.ypu.edu.tw

**Abstract.** The risk of the Dominant Strategic payoff (DS payoff) plays very important role in decision-making process when the payoffs are not realized. We examine the risk effect on the NE payoff and show that the distance level of two strategic payoffs eliminates the risk effect of the DS payoff. It is worthy to note that the risk effect of the DS payoff on the NE payoff, nevertheless, comparing with the DS payoff, the NE payoff with higher expected value and lower variance. Moreover, the higher the standard deviation of the DS payoff, which is larger than 1, is, the higher the coefficients of the NE payoff are.

**Keywords.** Payoff uncertainty, Risk change, Game theory, Simulation-Based Game

### 1 Introduction

Game theory is an optimal control and decision making method which was first introduced by Von Neumann and Morgenstern [8] then engaged in Nash equilibrium (NE) concept by Nash [7]. However, uncertain reality is hard to discuss in game theory which has a lot of assumptions and un-adoptions, especially the distributed payoffs or strategies (this is an extension of mixed strategies concept), that is called random game. Uncertainty is derived in game theory to corresponding to the reality.

Most game models in literatures are based on the assumption from strategy uncertainty, even distributed payoff is also assumed by the concept of mixed strategy. Harsanyi [3] models a mixed-strategy game with small random fluctuations in the payoffs and proposed stable mixed strategy equilibrium. Friedman and Mezzetti [2] generate Markov process to two action groups and then resulted in better-reply dynamic can cause that long-term Nash equilibrium has weak finite improvement while Nash equilibrium can be Pareto optimal Nash equilibrium when players make mistakes and simultaneous sampling. Miskin and Troile [6] intend to build a class of timing strategies called “Markovian” that has a state parameter which may have randomly. Bárány, Vempala & Vetta [1] use Las Vegas algorithm to classify that a 2-player random game has Nash equilibrium with supports of size two with high probability which is shown in mixed strategy. Hofbauer and Sandholm [4] test that the players have opportunities to update their strategies and proved that the evolutionary process in the middle and long run can converge to Nash equilibrium.

The most literatures of game theory focus on the expected payoff to solve the equilibrium strategy by mathematics without noticing the variance effect of strategies. Therefore, we establish a scenario that there are two investors, one is major investor as Player 1, and the other is all other investors as Player 2. They have two strategies, one is risky stock, and the other is less risky stock. Because of the existence of risk, the payoffs are Normal distribution with different mean and variance. Each player decides to earn maximum payoff when they both know the game structure and every player’s information. Although the game theory seems unsuitable for finance by two-person game, we can consider the rival is the index of stock market and the strategies can be divided into considerable stock category and other stock categories, or considerable stock and other stocks. In contrast to Vorobeychik [9], our model is a simulation-based game but is not based on strategy choosing from normal distribution, but on payoff. Lee [5] also investigates the strategic payoffs with Normal distribution in 2 x 2 game, by contrast, this paper focuses on the changed variance of DS payoff. This assumption is suitable for the stock type that single stock has higher return and risk, whereas the indexed stock has high return and less risk. This paper also investigates the situation where the low return and risk stock and high return and risk, to show the average s and variances of two stocks in NE payoff distribution.

In fact, we can run the goodness of fit to estimate the distribution of stock price by curve-linear method. Thus, the payoffs in payoff matrix can be set a specific distribution, corresponding to the reality and accurate the forecasting of stock payoff. The structure of the paper is as follows. Section 2 describes the model setting and the simulation procedures. Section 3 examines the simulation results from the situations in which have four cases to highlight the change of variance effect NE payoff distribution and to compare payoff distribution of Nash equilibrium and the dominant strategy. The most important result is the coefficient patterns of the NE payoff with the change of standard deviation. Section 4 concludes.

### 2 Model and simulation procedures

### 2.1 The model

Consider a 2 x 2 game matrix in Table 1 with symmetric payoffs and the payoffs satisfies X2 > X1, where X1 and X2 are 0 and 2. Players know the payoff matrix, their dominant strategies and the decision making rule, which is the player compares his strategic payoffs and chooses the strategy with maximized payoffs, MAX(X1, X2) and MAX(10, 5). In the certain situation, the best-response strategy for Player 1 is 'U', while that for Player 2 is 'L'. Thus, Nash equilibrium is (U, L).

Table 1. Payoff matrix of two-person game with dominant strategy.

| Player 1 \ Player 2 | L | R |
|---|---|---|
| U | X1, X2 | 10, X1 |
| D | X1, 10 | 5, 5 |

When X1 and X2 are random variables, players know only their strategies and the decision making rule, but also the distributions and coefficients of random variables, for example, E(X1) and Var(X1). They also know E(X2) > E(X1). However, players do not know the realized payoffs from X1 and X2 when they make decisions. For example, the players buy a stock today and the payoff is realized after a few days.

The risk can be represented by the standard deviation, σ, or variance of Normal distribution. We investigate the risk effect on the NE payoff from two ways. One is the examples in the below table where the expected payoffs of dominant strategy are divided into small means and large means in order to discuss how the change of variance in different cases can have impact on the NE payoff distribution.

Table 2.

| Case number | Label of NE payoff | Distribution of X1 | Distribution of X2 | |
|---|---|---|---|---|
| Case 1 | Case 1-1 | Y1 | N(0,1) | N(2,1) |
| Small | Case 1-2 | Y2 | | N(2,4) |
| strategic | Case 1-3 | Y3 | | N(2,16) |
| payoffs | Case 1-4 | Y4 | | N(2,64) |
| Case 2 | Case 2-1 | Y5 | N(100,1) | N(120,1) |
| Large | Case 2-2 | Y6 | | N(120,4) |
| strategic | Case 2-3 | Y7 | | N(120,16) |
| payoffs | Case 2-4 | Y8 | | N(120,64) |

The other is the standard deviation from 0.05 to 9 changes the four coefficients of the NE payoffs. The parameter effect of probability distribution cannot be derived from mathematics; therefore, the computer simulation is the only method that we can use.

### 2.2 The simulation procedures

The computer simulation method is getting a random number that is from the cumulative probability of a special probability distribution, X ~ f_X(x), F_X(x) = P( X ≤ x ) ~ U(0, 1), and uses the inverse function of the distribution function to obtain the random variable, x = F_X^{-1}(RND) because RND = F_X(x) , which must be the continuous type. RND is a random number, if the random variable value can be considered a data set, when the data set has many values the data set is established a frequency table as the probability distribution when the data size is very large (The Law of Large Numbers). The data set, {X1, X2, ..., Xn}, has a 1-random-variables value from the probability distribution simulator. The data set is random and follows a special
