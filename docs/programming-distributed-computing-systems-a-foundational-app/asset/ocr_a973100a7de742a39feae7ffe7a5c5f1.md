7. Modify the ticker example in section 4.1 to accept two kinds of messages: `nil` to tick and continue to increment the time, or an actor name as a customer to be sent the current ticker’s time. Is a value `always` sent to the customer? *Hint:* Recall the requirement of fairness on valid actor computation paths.³

8. What problems may arise if an actor configuration does not follow the syntactic restrictions described in section 4.2.1? Does the model prevent ill-formed messages (e.g., a message directed to a number) from appearing in actor configurations? What about ill-formed behaviors (e.g., nonlambda abstractions)?

9. Modify the actor semantics so that on message reception, the reduction context of the `ready(b)` redex is not discarded. Instead, a new anonymous actor should be created to carry out the remaining computation.⁶ This new anonymous actor can create other actors and send messages, but it cannot receive new messages, since its name is unknown. *Hint:* You need to modify the rcv rule.

10. Given the actor expression `seq(send(a,2), send(a, 1))`, eliminate syntactic sugar (`seq`) and decompose the expression into a reduction context and a redex.

11. Prove lemma 4.1, i.e., prove that all actor expressions are uniquely decomposable into a reduction context and a redex.

12. Consider the following two expressions:
`e1 = ready(λn.seq(send(a,nil), ready(sink)))`
`e2 = ready(λn.if (n = 1,send(a,nil),ready(sink)))`
(a) Create an observing context that cannot distinguish between e1 and e2.
(b) Create an observing context that can distinguish between e1 and e2.

13. Prove that e1 ≡₃ e2 does not imply e1 ≡₁ e2.

# Notes

1. Chapter 2 discussed how we can encode booleans, conditionals, numbers, and pairs in the pure λ calculus.

2. Sections 2.7 and 2.8 discussed in detail the sequencing (`seq`) and recursion (`rec`, which is the same as Y) combinators that we use here.

3. We use a, [e ↦ a] to denote the extended map a', which is the same as a except that it maps a to e, i.e., a'[e] = e ∀a' ≠ a, a'[a'] = a[a']. We use ⊎ to denote multiset union.

4. See exercise 9 for an alternative definition.

5. Find out about unbounded nondeterminism, a property that distinguishes actor computation from other models of concurrent computation such as the π calculus and from more general models of computation such as Turing machines.

6. This is the semantics of the become primitive in Agha et al. (1997).