need to decide whether to associate nodes with nonexecutable statements such as variable and type declarations; here we do not.

```
1. Program triangle2 'Structured programming version of simpler specification
2. Dim a,b,c As Integer
3. Dim IsATriangle As Boolean
   Step 1: Get Input
4. Output("Enter 3 integers which are sides of a triangle")
5. Input(a,b,c)
6. Output("Side A is ","a)
7. Output("Side B is ","b)
8. Output("Side C is ","c)
   'Step 2: Is A Triangle?
9. If (a < b + c) AND (b < a + c) AND (c < a + b)
10. Then IsATriangle = True
11. Else IsATriangle = False
12. Endif
   'Step 3: Determine Triangle Type
13. If IsATriangle
14. Then If (a = b) AND (b = c)
15. Then Output ("Equilateral")
16. Else If (a <> b) AND (a <> c) AND (b <> c)
17. Then Output ("Scalene")
18. Else Output ("Isosceles")
19. Endif
20. Endif
21. Else Output("Not a Triangle")
22. Endif
23. End triangle2
```

A program graph of this program is given in Figure 9.1. Examine it closely to find graphs of the structured programming constructs we discussed in Chapter 4. Nodes 4 through 8 are a sequence, nodes 8 through 12 are an if-then-else construct, and nodes 15 through 22 are nested if-then -else constructs. Nodes 4 and 23 are the program source and sink nodes, corresponding to the single-entry, single-exit criteria. No loops exist, so this is a directed acyclic graph.

The importance of the program graph is that program execution correspond to paths from the source to the sink nodes. Because test cases force the execution of some such program path, we now have a very explicit description of the relationship between a test case and the part of the program it exercises. We also have an elegant, theoretically respectable way to deal with the potentially large number of execution paths in a program. Figure 9.2 is a graph of a simple (but unstructured!) program; it is typical of the kind of example used to show the impossibility of completely testing even simple programs (Schach, 1993). In this program, five paths lead from node B to node F in the interior of the loop. If the loop may have up to 18 repetitions, some 4.77 trillion distinct program execution paths exist.

# 9.1 DD-Paths

The best-known form of structural testing is based on a construct known as a decision-to-decision path (DD-Path) (Miller, 1977). The name refers to a sequence