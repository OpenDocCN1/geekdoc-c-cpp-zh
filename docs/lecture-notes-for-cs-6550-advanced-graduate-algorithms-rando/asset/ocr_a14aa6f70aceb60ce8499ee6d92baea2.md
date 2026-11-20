Initialize a forest \( F = (T, o) \). At the end of the algorithm \( F \) will be our Steiner tree. Another invariant will be that the forest \( F \) will always be a subgraph of the union of the \( T_C \)’s, and that the restriction of \( F \) to a particular \( C \) is a tree.

Initialize all dual variables \( y_S = 0 \) and initialize a "time" variable \( t = 0 \).

We gradually increase \( t \), and for all \( C \in \mathcal{C} \) we increase \( y_C \) at the same rate as \( t \). That is, for every time interval \( (t, t + \Delta t) \) in which we don't alter \( \mathcal{C} \), we increase each \( y_C \) by \( \Delta t \). Notice that in any time interval we are growing exactly one of the variables in the moat of each component \( C \), namely \( y_C \). And \( M_C \setminus \{y_C\} \) is the nothing but the set of variables that we have grown in the "history" of \( C \), which we will later use for our analysis.

Every once in a while, at time \( t \) one of the constraints \( \sum_{e \in \delta(S)} y_S \le c_e \) becomes tight for some edge \( e \). By construction, we know that one of the endpoints of this edge is in one of the components \( C_i \) of \( \mathcal{C} \). Let \( u \) be this endpoint and let \( v \) be the endpoint which is not in \( C_i \).

Case 1: \( v \) belongs to some other component \( C_j \). Then we combine \( C_i \) and \( C_j \) into a new component \( C' \). We set \( T_{C'} = T_{C_i} \cup T_{C_j} + e \). That is, we combine the two trees into a larger tree. By invariant, the restriction of \( F \) to each of these two components is a tree, so the combined tree \( T_{C'} \) contains a path \( p \) connecting \( F \cap C_i \) and \( F \cap C_j \). We add \( p \) (its vertices and edges) to our forest \( F \), which now has one less component (and so does \( \mathcal{C} \)).

We also combine the moats by setting \( M_{C'} = M_{C_i} \cup M_{C_j} \)

Case 2: \( v \) does not belong to any component in \( \mathcal{C} \). Then we simply add \( v \) to \( V(T_C) \) and \( e \) to \( E(T_C) \). We also add variable \( y_{C \cup \{v\}} \) to \( M_{C_i} \)

We stop when there is only one component. By construction, at this point \( F \) is a tree connecting all the terminals. The moat of each component keeps track of all the dual variables that we have increased for that component. So the moat of the one component left at the end contains all the dual variables which have been charged throughout the algorithm.

# 22.6 Performance analysis

Define \( F_C \) to be the restriction of \( F \) to component \( C \), and define \( y(C) = \sum_{S \in M_C} y_S \) and \( cost(C) = \sum_{e \in E(F_C)} c_e \)

Claim: At any time \( t \), for any component \( C \) we have \( cost(C) \le 2(y(C) - t) \)