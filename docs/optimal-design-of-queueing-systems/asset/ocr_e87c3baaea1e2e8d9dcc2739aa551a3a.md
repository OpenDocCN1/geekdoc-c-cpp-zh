with \(\lambda^* = \Lambda\) if and only if

\(U'(\Lambda-) \ge \pi(\Lambda) \ge U'(\Lambda) = 0 .\) (2.16)

# ## 2.3 GI/GI/1 Queue with Probabilistic Joining Rule

In this section we consider a special case of our general model, in which we are able to give a precise behavioral interpretation of the individually optimal allocation of flow. This interpretation is based on the assumption that we have individually optimizing customers with heterogeneous utilities (random rewards). The customers behave like players in a noncooperative game, and we show that the individually optimal arrival rate (as defined in Section 2.1.1) is in fact the arrival rate corresponding to the (unique) Nash equilibrium of this game.

We first provide an informal description of the behavior of the customers. Later, we shall give a more formal development.

We assume that there is a stream of *potential* arriving customers with a fixed rate \(\Lambda\). Each potential customer may either join the system or balk. The customers who join the system constitute the *actual* arriving customers (or more simply the *arrivals*). Each potential arriving customer has an associated reward which it will receive if it joins the system and receives service.

Customers are self-optimizing. They cannot observe the congestion in the system, however, before deciding whether or not to join. Hence, they do not know the actual full price of admission before entering. We assume that customers form an estimate or prediction, \(\tilde{\pi}\), of the admission price, \(\pi\), and base their join/balk decision on this predicted price. (We shall discuss possible mechanisms for forming this prediction presently.) A potential arriving customer, seeking to maximize its net benefit, has an incentive to join the system if its reward exceeds the predicted price, \(\tilde{\pi}\). If its reward is less than the predicted price, then the customer will be indifferent between joining and balking. The resulting actual (or entrance) rate \(\lambda\) will then be the product of \(\Lambda\) and the proportion of potential arrivals that enter the system.

A predicted price \(\tilde{\pi}\) is *individually optimal* (a Nash equilibrium) if no customer has an incentive to deviate unilaterally from the join/balk decision based on \(\tilde{\pi}\). This will be the case if and only if \(\tilde{\pi} = \pi = \pi(\lambda)\), that is, the predicted price equals the actual price.

Here is a formal description of the system. Consider a single-server queueing facility. Customers are served according to a FIFO queue discipline, with i.i.d. service times distributed as a generic random variable \(S\). The service rate is \(\mu := (\mathbf{E}[S])^{-1}\). Potential arrivals occur according to a renewal process with rate \(\Lambda\). Suppose that each potential arriving customer places a certain value on entering the system and that the values of successive customers are independent and identically distributed random variables with distribution function, \(F(r) = P\{\mathbf{R} \le r\}, r \ge 0\). Thus the generic random variable \(\mathbf{R}\) represents the value (or reward) associated with an arbitrary potential ar