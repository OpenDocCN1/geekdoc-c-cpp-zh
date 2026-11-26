find the minimum cost function, even if it takes very large computational resources. In these cases, it is useful to know the basic techniques described in the following sections.

# ## 18.4.1 Satisfiability problems

To work on a specific model, we introduce the *satisfiability problem* (or SAT in short), which is easy to describe, while being very general since the majority of optimization problems can be rewritten as a satisfiability problem. A satisfiability problem is represented by N boolean variables, assuming only the truth values, false and true, \(x_i \in \{0,1\}\), and M constraints preventing the variables to take certain configurations. It has been proven that each satisfiability problem can be written as a logical expression, similar to the following one:

```
F = (x_1 \lor \bar{x}_3) \land (x_2) \land (x_1 \lor x_2 \lor \bar{x}_4) \land (\bar{x}_1 \lor \bar{x}_2) \land (\bar{x}_3 \lor x_4) . \quad (18.10)
```

The constraints are represented by the expressions between parentheses. These contain variables or negated variables (those with a bar on top), combined only with the logical OR operator (\(\lor\)). The formula \(F\) results to be true if and only if each constraint has been satisfied, i.e., if each expression between parentheses is true, as these are combined with logical AND operators(\(\land\)). In the formula (18.10) we have four variables and five constraints. The second constraint requires \(x_2\) to be true, i.e., \(x_2 = 1\), while the first one demands \(x_1\) to be true or \(x_3\) to be false. So, configurations where both \(x_1 = 0\) and at the same time \(x_3 = 1\) are forbidden.

A configuration \(\vec{x} \equiv (x_1, \dots, x_N)\) is called a solution to the problem if it satisfies all constraints. The solutions to the formula (18.10) are the following three: \((0, 1, 0, 1)\), \((1, 0, 0, 1)\) and \((1, 0, 1, 1)\). To establish an analogy with the minimization problem of a cost function, we also introduce a cost function counting the number of violated clauses in a configuration. So, the solutions are those configurations with zero cost. Generally, when the number of constraints is much larger than the number of variables, the problem no longer admits any solutions. In this case, the optimization problem consists in finding the configuration with minimum cost (which is now positive). We may also add a weight to each constraint (for example, because it is more important that some of them be satisfied rather than others). In this case, we define the cost function as the sum of the weights of the unsatisfied constraints.

It is evident that the search for *one* solution is easier than finding *all*