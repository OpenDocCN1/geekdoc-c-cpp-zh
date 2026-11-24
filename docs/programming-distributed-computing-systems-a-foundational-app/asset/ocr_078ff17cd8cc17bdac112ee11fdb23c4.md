+   4. Modify the dining philosophers example in SALSA (see section 9.4.3) so that philosophers cannot deadlock.
+   5. How would you implement token-passing continuations in terms of actor creation and message passing?
+   6. How would you implement join blocks in terms of actor creation and message passing?
+   7. How would you implement first-class continuations in terms of actor creation and message passing?
+   8. The join director behavior illustrated in figure 9.13 does not contact the customer actor until it has received all the results from its coordinated actors. Modify the `JoinDirector` definition to tolerate non-Byzantine failures as follows:
+      (a) the customer actor is notified once a majority of responses has been received.
+      (b) a `timeout` is used to notify the customer actor of partial results if not all results have arrived by the designated timeout.
+   9. Write a distributed queue abstract data type in SALSA.
+   10. Create a `dining nomad philosophers` example in SALSA. Philosophers eat in a dining room and think in a `thinking room`, assuming different rooms are in different sites.
+   11. Create a `mobile address book` behavior that keeps track of contacts (name, email, phone). Start it in a site, query it, update it, migrate it to another site, and query it and update it again.
+   12. Develop a `work stealing` framework in SALSA to distribute computations over the Internet.

# Notes

+   1. We use \(\alpha, [e]_U\) to denote the extended map \(\alpha'\), which is the same as \(\alpha\) except that it maps \(a\) to \(e\), i.e., \(\alpha'[a] = e \land \forall a' \neq a [\alpha'[a'] = \alpha[a']]\). We use \(\emptyset\) to denote empty maps and multisets.
+   2. We use \(\uplus\) to denote multiset union.
+   3. Find out about *unbounded nondeterminism*, a property that distinguishes actor computation from other models of concurrent computation such as the \(\pi\) calculus and from more general models of computation such as Turing machines.