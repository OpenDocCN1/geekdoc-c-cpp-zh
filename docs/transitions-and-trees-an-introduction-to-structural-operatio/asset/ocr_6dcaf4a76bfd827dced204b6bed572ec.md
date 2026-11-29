![](bbox=[0.16, 0.08, 0.84, 0.27])

Figure 6.1 Example of a variable environment and a store

Example 6.5 Figure 6.1 shows an example of a variable environment and a store. We here have three variables, x, y and z. envy is the function described by the arrows between Var U {next} and Loc. From these arrows we see the following: x is bound to the location l1. The variables y and z are both bound to the location l2 – so if one of these two variables are updated, so is the other one. The next free location is l3. No other variables are bound to any location. sto is the function described by the arrows between Loc and Z. This function tells us that the content of location l1 is 8 and that the content of l2 is 1964. The contents of all other locations are undefined.

A moment's thought 6.6 What is the value of the variable x in Example 6.5? What is the value of z ?

It is straightforward to relate the environment-store model to the simple state model from Chapter 4. This was the model where a state is a function s : Var → Z.

Here, every pair (env, sto) gives rise to a state given by the function composition sto ∘ env; the value v of the variable x can be found as v = sto(env x)

So far, we have defined only a model of variable bindings. We will also need a notion of procedure environments that will allow us to describe the binding of procedures. However, the model of procedure bindings will depend on the scope rules that we chose, so the definition of procedure environments is postponed to Section 6.6.