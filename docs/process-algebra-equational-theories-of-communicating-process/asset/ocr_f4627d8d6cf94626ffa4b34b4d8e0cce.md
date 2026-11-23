The transfer conditions are illustrated in Figures 3.4 and 3.5. These figures show the transition systems starting from s and t as consisting of disjoint sets of states, but this is just done for clarity; it is possible that states are shared.

Two transition systems s, t ∈ S are bisimulation equivalent or bisimilar, notation s \Leftrightarrow t, if and only if there is a bisimulation relation R on S with (s, t) ∈ R.

![](bbox=[0.15, 0.32, 0.85, 0.49])

![](bbox=[0.15, 0.52, 0.85, 0.69])

One can think of the notion of bisimilarity in terms of a two-person game. Suppose two players each have their own behavior, captured in the form of a transition system. The game is played as follows. First, one of the players makes a transition or move from the initial state of his or her transition system. The role of the other player is to match this move precisely, also starting from the initial state. Next, again one of the players makes a move. This does not have to be the same player as the one that made the first move. The other must try to match this move, and so on. If both players can play in such a way that at each point in the game any move by one of the players can be matched by a move of the other player, then the transition systems are bisimilar. Otherwise, they are not.