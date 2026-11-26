where \( 0 < \alpha < 1 \) is a smoothing factor.

Finally, we update the cost \( c_{t+1} \) with the “observed cost” \( \hat{c}_{t+1} \) which we write simply as

\( c_{t+1} = \hat{c}_{t+1} . \) (1.13)

Equation (1.13) is an example of a state variable that we observe rather than compute, as we did with the inventory \( R_t^{inv} \) in (1.8). Equation (1.8) is sometimes referred to as “model based” while Equation (1.13) is called “model free.”

Our transition function

\( S_{t+1} = S^M(S_t, x_t, W_{t+1}) \)

consists of the Equations (1.8) - (1.13).

+   5) Finally, our single period contribution function would now be written

\( C(S_t, x_t, \hat{D}_{t+1}) = -c_t x_t + p \min\{R_t + x_t, \hat{D}_{t+1}\} ,\)

where the only difference with the simpler inventory problem is that the cost \( c \) is now time-dependent \( c_t \). We break from our convention of writing the contribution as \( C(S_t, x_t) \) and allow it to include revenues from the demands \( \hat{D}_{t+1} \).

We now state our objective function formally as

\( \max_\pi \mathbb{E} \left\{ \sum_{t=0}^T C(S_t, X^\pi(S_t), \hat{D}_{t+1}) | S_0 \right\} . \) (1.14)

The optimization \( \max_\pi \) means that we are searching over all possible policies, which literally means searching over all the different functions we might use to make a decision.

Recall that above we stated that the index \( \pi \) carries information about the type of function \( f \in \mathcal{F} \), and any tunable parameters \( \theta \in \Theta' \). In practice, the search over the types of functions \( f \in \mathcal{F} \) tends to be ad hoc (a knowledgeable analyst chooses functions that make sense for a problem), whereas a computer algorithm performs the search for the best value of \( \theta \in \Theta' \).