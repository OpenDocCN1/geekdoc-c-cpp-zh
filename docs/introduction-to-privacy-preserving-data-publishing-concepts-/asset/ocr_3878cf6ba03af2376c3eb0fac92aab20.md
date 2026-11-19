will increase its expected utility given the preferences of the outcomes, the structure of the game and the belief of others' strategies.

Solution Concepts: Game theory uses different techniques to determine the outcome of the game. These outcomes are the stable or the equilibrium points of the game. The most well known equilibrium concept is known as the Nash equilibrium. It states that each player plays its best strategy to maximize the utility, given the strategies of the other players.

# DEFINITION 11.2 Nash Equilibrium

A strategy profile \(s^* = \{s_1^*, s_2^*, ..., s_n^*\}\) is a Nash equilibrium if this strategy profile maximizes the utility of every player, i. Formally

\(\forall i u_i(o(s_i^*, s_{-i}^*)) \ge u_i(o(s_i', s_{-i}^*)), \forall s_i\) (11.4)

Nash equilibrium is the point where no player can take advantage of the other player's strategy to improve his own position.

For the given example, both the players will play the strategy “defect” since that ensures better payoff regardless of what another player chooses.

# Iterated Prisoner's Dilemma

Prisoner's Dilemma (PD) is a classical example of a non-cooperative game, which can be used to describe the decision making process regarding contribution of the rational parties. In PD, two players can choose to cooperate or defect one another. If both the players cooperate, they can receive some benefits. If both defect, they receive punishments. If only exactly one cooperates, then the cooperator gets the punishment while the other player receives benefit. The payoff matrix of Figure 11.8 is a canonical example of the prisoner's dilemma.

Certainly, the mutual benefit of both the players is to cooperate. However, from each player’s perspective, defect is the best strategy. For example, Player 1 notices that it always gets higher payoff by choosing defect than cooperate irrespective of the strategy of Player 2. Thus, the Nash equilibrium of PD given in Figure 11.8 is to defect for both the players. However, cooperation can emerge as Nash equilibrium, if this one shot game is played repeatedly. Such a repeated game is known as iterative prisoner’s dilemma. In an iterated PD game, each player selects its strategy based on the strategy of the other player in the previous games. This allows players to cooperate with each other. Generous Tit for Tat (GTFT) is a well known strategy that enables cooperation to emerge as the Nash equilibrium. In GTFT strategy, each player behaves as the other player does. However, occasionally a player is generous by cooperating even if its opponent defects. It has been proven that GTFT strategy enforces all the players to cooperate in an iterative prisoner’s dilemma [24].