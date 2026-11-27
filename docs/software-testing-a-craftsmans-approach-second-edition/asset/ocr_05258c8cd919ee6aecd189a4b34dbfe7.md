We will start by growing our working definition of a program slice. We continue with the notation we used for define-use paths: a program P that has a program graph G(P) and a set of program variables V. The first try refines the definition in Gallagher (1991) to allow nodes in P(G) to refer to statement fragments.

# Definition

Given a program P and a set V of variables in P, a slice on the variable set V at statement n, written S(V, n), is the set of all statements in P that contribute to the values of variables in V.

Listing elements of a slice S(V, n) will be cumbersome because the elements are program statement fragments. It is much simpler to list fragment numbers in P(G), so we make the following trivial change (it keeps the set theory purists happy):

# Definition

Given a program P and a program graph G(P) in which statements and statement fragments are numbered, and a set V of variables in P, the slice on the variable set V at statement fragment n, written S(V, n), is the set of node numbers of all statement fragments in P prior to n that contribute to the values of variables in V at statement fragment n.

The idea of slices is to separate a program into components that have some useful (functional) meaning. First, we need to explain two parts of the definition. Here, we mean “prior to” in the dynamic sense, so a slice captures the execution time behavior of a program with respect to the variable(s) in the slice. Eventually, we will develop a lattice (a directed, acyclic graph) of slices, in which nodes are slices and edges correspond to the subset relationship.

The “contribute” part is more complex. In a sense, data declaration statements have an effect on the value of a variable. For now, we simply exclude all nonexecutable statements. The notion of contribution is partially clarified by the predicate (P-use) and computation (C-use) usage distinction of Rapps (1985), but we need to refine these forms of variable usage. Specifically, the USE relationship pertains to five forms of usage:

+   P-use used in a predicate (decision)
+   C-use used in computation
+   O-use used for output
+   L-use used for location (pointers, subscripts)
+   I-use iteration (internal counters, loop indices)

While we are at it, we identify two forms of definition nodes:

+   I-def defined by input
+   A-def defined by assignment

For now, presume that the slice S(V, n) is a slice on one variable; that is, the set V consists of a single variable, v. If statement fragment n is a defining node