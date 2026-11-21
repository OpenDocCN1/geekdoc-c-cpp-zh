
The first clause for append is the only one involved in the proof. The Prolog system tries to unify the query term with the fact term append([], B, B). In the process, it tries to unify X with [a | X]. If it were performing the occurs check, it would fail at that point. But it isn't, and it doesn't. The answer even makes sense, in a certain way. What SWI Prolog prints as [a **] is a cyclic term, a circular linked list of as. That might be thought of as an infinite list of as, and that might be thought to satisfy the query, because an infinite list of as is a list whose head is the atom a and whose tail is ... an infinite list of as! The ISO standard for Prolog says that the result of a unification of two terms that should fail the occurs check is undefined. This means that Prolog language systems are allowed to skip the occurs check, and Prolog programmers are not allowed to depend on the results.

## 20.3 A Procedural View

Thinking of each rule as giving a procedure for proving a particular kind of goal can help you understand how Prolog works. Consider this simple rule:

```
p :- q, r.
```

This rule can be thought of as a procedure for proving goals: to prove a goal, unify it with p, then prove q, and then prove r. If all three of these steps succeed, the goal is proved. If any one of these three steps fails, the goal cannot be proved with this procedure.

Facts can also be thought of as procedures. Consider this fact:

```
s.
```

Taking the procedural view, it can be thought of as a procedure for proving goals: to prove a goal, unify it with s. If this step succeeds, the goal is proved. If not, the goal cannot be proved with this procedure.

This program gives a complete way to prove a goal term p:

```
p :- q, r.
q :- s.
r :- s.
s.
```

The sequence of steps taken by a Prolog system when the goal p is attempted with this program is easy to imagine procedurally. It is a bit like the sequence of steps taken by a Java system when the method p is called in this program:

```
boolean p() { return q() && r(); }
boolean q() { return s(); }
boolean r() { return s(); }
boolean s() { return true; }
```

Similarly, consider the sequence of steps taken by a Prolog system when the goal p is attempted with this program:

```
p :- p.
```

It is an infinite loop, a bit like the sequence of steps taken by a Java system when the method p is called in this program:

```
boolean p() { return p(); }
```

Unfortunately, the procedural view of Prolog rarely parallels a conventional procedural execution this simply. There are two major complications: backtracking and substitution.

### Backtracking

Let's look at backtracking first. Consider this program (where the clauses are numbered for future reference):

```
1. p :- q, r.
2. q :- s.
3. q.
4. r.
5. s :- 0=1.
```

This program gives two different procedures for proving the goal q. Which one will Prolog use? The answer is that Prolog uses backtracking to explore all possible targets of a procedure call in the order given, until it finds as many successes as the caller requires or until it exhausts all the possibilities. In the example above, with the goal term p, Prolog follows the procedure of clause 1 and first tries to prove q. To do that, it follows the procedure of clause 2 and tries to prove s. To do that, it follows the procedure of clause 5 and tries to prove 0=1. That fails, so it looks for any other procedure for proving s. There isn't one, so it backtracks to an earlier point and looks for any other procedure for proving q. Now it finds the procedure for proving q in clause 3, and from there the rest of the proof runs smoothly.

### Substitution

The other major complication in the Prolog execution model is substitution. The previous examples were free of variables, but no realistic Prolog program is that simple. A procedure computes substitutions for variables as it goes. The initial substitution is the MGU of the goal term and the head of the clause. An additional substitution is supplied by the proof of each condition in a rule. Before the proof of a condition in a rule is attempted, all the substitutions for the rule up to that point are applied to it.

For example, consider this rule, annotated with substitutions:

```
σ₁      σ₂      σ₃
p ( f ( Y ) ) :- q ( Y ) , r ( X ( Y ) ).
```

This procedure for p computes the three substitutions shown. The first, σ₁, is the initial substitution for p: the MGU of the goal being proved and the head term of the rule, p ( f ( Y ) ). This substitution is applied to the first condition, so what the system tries to prove as the first condition is not q ( Y ), but σ₁ ( q ( Y ) ). The proof of this first condition produces the next substitution σ₂. Now both substitutions are applied to the second condition, so what the system tries to prove as the second condition is not r ( Y ), but σ₂ ( σ₁ ( r ( X ) ) ). The proof of that second condition produces the next substitution σ₃. Finally, all three substitutions are composed, making a new substitution σ such that for any term x, σ(x) = σ₃(σ₂(σ₁(x))). This is the substitution the procedure for p will return to its caller—the substitution used to make a provable instance of the original goal term.

Substitution and backtracking work together. Backtracking tries different ways of proving a goal. Each way makes its own series of substitutions. Consider this program (numbered for future reference), which includes the same rule for p that was just examined:

```
1. p ( f ( Y ) ) :- q ( Y ) , r ( X ( Y ) ).
2. q ( g ( Z ) ) .
3. q ( h ( Z ) ) .
4. r ( h ( a ) ) .
```

Let's start with the goal term p ( X ). Prolog uses the procedure of clause 1 to prove it. Prolog starts with the substitution σ₁ = [X ← f ( Y ) ], which is an MGU of the goal term and the head of clause 1. Now it advances to the first condition of the rule. It tries to prove σ₁(q ( Y )), which is just q ( Y ), using the procedure of clause 2. The MGU of this goal and the fact is σ₂ = [Y ← g ( Z ) ]. This substitution is returned to the procedure for p. The next step is to try to prove σ₂(σ₁(r ( Y ))), which is the term r ( g ( Z ) ). The only clause for r is a fact that does not unify with this goal, so that fails. Backtracking, Prolog looks for any other way to prove q ( Y ) and finds one using the procedure of clause 3. The MGU of this goal and the fact is σ₂ = [Y ← h ( Z ) ]—this is a different σ₂ as the system has backtracked to a point before the first σ₂ was found. This substitution is returned to the procedure for p. The next step is to try to prove σ₂(σ₁(r ( Y ))), which now is the term r ( h ( Z ) ). Prolog finds the fact in clause 4; the MGU of the goal and this fact is σ₃ = [Z ← a]. This substitution is returned to the procedure for p. The result of applying all three substitutions to the original goal term gives the instance of the goal that was actually proved: \(\sigma_3(\sigma_2(\sigma_1(X))) = p(f(h(a)))\).

As the previous example shows, you have to think not only of the flow of control, but also of the flow of substitutions. Thinking of Prolog clauses as procedures, substitutions are like hidden parameters to those procedures. They carry information from the goal term into the procedure, and from each condition in a rule to the next, and finally back out again. Once you get the hang of the procedural view, it is reasonably intuitive and easy to work with. But it does not really explain backtracking properly. It just leaves it up to the Prolog system to somehow explore all possible targets of a procedure call in the order given. Now let's turn to a different way of thinking about how Prolog works, one that is more specific about back-tracking.

## 20.4 An Implementational View

For a complementary view of Prolog's model of execution, let's turn to a simple implementation of a Prolog interpreter.

### The Resolution Step

The basic step this interpreter uses is an operation called _resolution_. Resolution applies one clause from a program to make one step of progress on a list of goal terms to be proved. Here it is implemented as a function that takes a clause from the program and a list of goal terms to be proved and returns a new list of goal terms:

```
function resolution(clause, goals):
    let sub = the MGU of head(clause) and head(goals)
    return sub(tail(clause) concatenated with tail(goals))
```

This pseudo-code implementation treats a clause \(c\) as a list of terms. For a rule, the list contains the head term followed by the conditions. For a fact, the list contains only the one fact term. The pseudo-code uses the terms _head_ and _tail_ in their usual list-processing sense: the head is the first element of the list, and the tail is all the rest of the elements after the first.

As you can see, _resolution_ removes one term (the first) from the list of goals and adds zero or more terms in its place (the conditions of the rule). And, very importantly, it applies the MGU that unified the rule head and the goal term to all of the new goal list. Of course, this only works if the head of the clause and the
