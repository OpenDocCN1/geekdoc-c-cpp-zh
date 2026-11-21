```
solve([p(X)])
1. solve([(q(Y), r(Y)])
   1. nothing
   2. solve([r(g(Z))])
      1. nothing
      2. nothing
      3. nothing
      4. nothing
   3. solve([r(h(Z))])
      1. nothing
      2. nothing
      3. nothing
      4. solve([]) --> success!
   4. nothing
2. nothing
3. nothing
4. nothing
```

# Collecting the Substitutions

The solve procedure is unlike what Prolog language systems really do in one important way: it reports each success it finds by calling success, but it has no way to report the substitutions it used to find that success, as real Prolog language systems must. It does not even collect all the substitutions; it just applies them immediately to the goal list. One way to fix this, and make the procedure behave more like a real Prolog language system, is to pass the original query along as a parameter to solve and resolution. Every time resolution applies a substitution to the goal list, it also applies that same substitution to the original query. That way the effect of all the substitutions is collected and success is passed the instance of the query that was actually proved:

```
function resolution(clause, goals, query):
   let sub = the MGU of head(clause) and head(goals)
   return sub(tail(clause) concatenated with tail(goals), sub(query))
```

```
function solve(goals, query)
   if goals is empty then succeed(query)
   else for each clause c in the program, in order
      if head(c) does not unify with head(goals) then do nothing
      else solve(resolution(c,goals, query))
```

This now generates the same trace as before, but with the substituted query term carried along in a new parameter, and eventually passed to succeed: