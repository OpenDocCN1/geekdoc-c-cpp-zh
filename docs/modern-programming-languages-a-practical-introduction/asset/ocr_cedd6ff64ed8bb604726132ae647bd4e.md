But Prolog programming is not magic, and Prolog is not purely declarative. It has a declarative aspect, so each fact and rule can be thought of as a formal, logical assertion. It also has a procedural aspect, so each rule can be thought of as an instruction that says how to prove a given kind of goal, within the framework of Prolog’s overall algorithm for proving things. It is important to be aware of both aspects when working with Prolog.

# ## 19.6 A Word about Term Interpretation

Beginning Prolog programmers sometimes mistakenly assume that the language system understands atoms. Consider the following Prolog program:

```
pays(miller, apprentice).
pays(cook, miller).
pays(cook, farmer).
pays(diner, cook).
pays(housekeeper, cook).
pays(housekeeper, butler).
```

Does it look familiar? It should. It is exactly the first `relations` program, except that the eight atoms have been renamed.

To the human reader, the programs look very different, but to Prolog the difference is trivial. The names of the atoms suggest obvious interpretations to the human reader. While such interpretations are indispensable for understanding a program, it is important to remember that they are not part of Prolog. For example, you know many common-sense things about parenthood, such as the fact that two people cannot be each other’s parents. But a Prolog language system does not know such things, and they will not apply to a predicate named `parent` unless they are explicitly included as facts and rules in the database. The names of atoms in Prolog are no more significant than the names of variables in ML and Java. Meaningful names are chosen not because they matter to the language, but only because they make the program more readable.

# ## 19.7 Operators

Prolog has a number of predefined operators. An operator is a special predicate for which the Prolog language system will accept operator notation. For example, the predefined predicate named `=` takes two parameters and is provable if and only if those two parameters can be unified.