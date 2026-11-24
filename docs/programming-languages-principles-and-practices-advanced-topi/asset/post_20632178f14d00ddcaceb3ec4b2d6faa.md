
```
task body Mult is
begin
accept DoRow (i: in INTEGER) do
for j in 1..Size loop
c(i, j) := 0;
for k in 1..Size loop
c(i, j) := c(i, j) + a(i, k)*b(k, j);
end loop;
end loop;
end;
end Mult;
```

What is wrong with this solution?

- 13.41 This chapter ignored the question of formal semantics for concurrent programs. (Some studies are mentioned in the references.) Can you think of problems that may be encountered in applying axiomatic semantics to concurrent programs? What about denotational semantics?

- 13.42 The matrix multiplication solution in Ada of Figure 13.13 uses the size of the matrix to determine the number of tasks. Rewrite the solution to use a number of tasks specified as an input parameter to the ParMult function.

- 13.43 Or-parallelism in Prolog can be viewed as a parallel search of the tree of alternatives (see Chapter 4), where at each node a new process is created to search each child. Describe how these processes can coordinate their activities to allow backtracking.

- 13.44 Write a procedure to perform a parallel search of an unordered binary tree in:
  - (a) Java
  - (b) Java

- 13.45 Discuss the claim made in the text that or-parallelism is more natural for Prolog, whereas and-parallelism is more natural for Lisp.

- 13.46 Describe in detail the way or-parallel Prolog computes the three solutions to delete([1,-2,3],X,T) in parallel. What time savings would you expect (in terms of numbers of steps)?

- 13.47 How much actual parallelism is performed in the and-parallel Prolog example of generate on page 625? Explain.

- 13.48 In and-parallel Prolog, if a guard encounters an uninstantiated variable, execution is suspended until the variable is instantiated (by another process). Why is this necessary? Are there any problems with this requirement?

- 13.49 Explain why backtracking is difficult in and-parallel Prolog.

- 13.50 In Figures 13.4 and 13.5, the main process creates new child processes to compute the matrix product and then suspends until all the child processes have finished. This is wasteful. Rewrite these programs so that the main process also performs some computations in parallel with its children.

- 13.51 Compare the notion of mailbox to that of a buffer.

- 13.52 Suppose that two processes both attempt to increment a shared variable S that is unprotected by a mutual exclusion mechanism. Suppose the assignment

```
S := S + 1
```

consists within each process of three machine instructions:

- Load S into a reg
- Increment the reg
- Store the reg to S

What values might S have after both processes complete their increment operations? Show how each value can be obtained.

## Notes and References

The field of parallel/concurrent programming is a huge one, involving operating system, architecture, and language issues. In this chapter, we have barely touched on specific language issues, using primarily Java and Ada as our examples. Typically, an entire course is devoted to parallel programming, often using one of the language-independent protocols supported by third-party libraries. Two examples of useful texts in this area are Andrews [2000] and Wilkinson and Allen [1997].

Surveys of parallel programming languages include the September 1989 issue of ACM Computing Surveys (Vol. 21, No. 3) and the July 1989 issue of IEEE Software. Some individual articles from these issues are also mentioned in the following. Another survey article is Andrews and Schneider [1983].

Programming using Java threads is studied in Lea [2000], Horstmann and Cornell [1999] (Vol. II), and Arnold et al. [2000]. For an alternative view of threads, see Butenhof [1997], which describes the Pthreads standard for UNIX. Programming using Ada tasks and Ada95 protected types is studied in Cohen [1996]; see also Wegner and Smolka [1983].

A survey of parallel architectures appears in Duncan [1990]. The diagrams in Section 13.1 are adapted from Karp [1987], where several methods of adding parallelism to FORTRAN are also studied. See also Karp and Babb [1988] for examples similar to those of Section 13.2.

Semaphores were introduced by Dijkstra [1968b]. See Stallings [2000] for a study of their use in operating systems. Monitors were introduced by Hoare [1974] and made part of the Concurrent Pascal language designed by Brinch-Hansen [1975].

The question of scheduling policies, fairness, and starvation were only mentioned briefly in this chapter, and the associated issue of process priorities was not discussed at all. For a discussion of the Java approach, see Lea [2000], especially Sections 3.4.1 and 3.7. For a discussion of the Ada95 approach, see Cohen [1996], Section 18.6.

Message passing, including a theoretical framework called Communicating Sequential Processes, or CSP, was introduced by Hoare [1978]. CSP is often used as a basis for formal semantics and verification of concurrent programs; see Schneider [2000]. CSP was also the inspiration for the programming language Occam, designed to run on a proprietary parallel system called the transputer; see Jones and Goldsmith [1988]. For a different approach to formal semantics of concurrent programs using a technique called process algebra, see Milner [1994].

A description of Multilisp is in Halstead [1985]. QLisp is described in Goldman and Gabriel [1989]. Surveys of parallel logic programming include Kergommeaux and Codognet [1994], Ciancarini [1992], Shapiro [1989], and Tick [1991]. Parlog is studied in Conlon [1989], Gregory [1987], and Ringwood [1988]. FGHC is described in Ueda [1987]. Concurrency and constraints in logic programming (Chapter 4) are closely related; see Ueda [2000] or Saraswat and Van Hentenryck [1995].

Information on various protocols for distributed parallel computing on networks can be found in Horstmann and Cornell [1999], Vol. II (Java's RMI), and Pacheco [1996] (MPI). Books on CORBA and COM are too numerous to mention, since these protocols are used for program interoperability as well as concurrency. A brief introduction can be found in Horstmann and Cornell [1999].

Several projects have used the Internet as a large parallel processing system; perhaps the best known is the Great Internet Mersenne Prime Search Project (see www.mersenne.org), which currently holds the record for the largest known prime number.

Erlang is described in Armstrong [2007] and [2010].

Abelson et al. 1998. “Revised Report on the Algorithmic Language Scheme.” Higher-Order and Symbolic Computation 11(1): 5–105, August 1998. (Also known as “R5RS.”)
Abelson, H., and G. J. Sussman with Julie Sussman. 1996. Structure and Interpretation of Computer Programs (2nd ed.). Cambridge, MA: MIT Press.
Appel, A. W., and J. G. Bellocan. 1991. “Overview of the CHIP Compiler System.” In K. Furukawa (Ed.), Logic Programming, Proceedings of the Eighth International Conference, Paris, France; Cambridge, MA: MIT Press, pp. 775–789.
Aho, A. V., J. E. Hopcroft, and J. D. Ullman. 1983. Data Structures and Algorithms. Reading, MA: Addison-Wesley.
Aho, A. V., B. W. Kernighan, and P. J. Weinberger. 1988. The AWK Programming Language. Reading, MA: Addison-Wesley.
Allen, J. R. V. B., and R. D. Jenks. 1986. AXIOM: The Scientific Computation System. Reading, MA: Addison-Wesley.
Alexe, A. 2001. Modern C++ Design: Generic Programming and Design Patterns Applied. Reading, MA: Addison-Wesley.
Andrews, G. R. 2000. Foundations of Multithreaded, Parallel, and Distributed Programming. Reading, MA: Addison-Wesley.
Andrews, G. R. and F. B. Schneider. 1983. “Concepts and Notations for Concurrent Programming.” ACM Computing Surveys 15(1): 3–43.
ANSI-X3J15A. 1983. Military Standard: Ada Programming Language. Washington, DC: American National Standards Institute.
ANSI-X3.226. 1994. Information Technology—Programming Language—Common Lisp. Washington, DC: American National Standards Institute.
Antoniou, G. and M. Wrights. 1997. Nonmonotonic Reasoning. Cambridge, MA: MIT Press.
Antony, S. and Harun, M. 2010. “Functional Logic Programming.” Communications of the ACM, 53(4), pp. 74–85.
Appel, A. 1992. Compiling with Continuations. Cambridge, UK: Cambridge University Press.
Appel, A. and D. MacQueen. 1994. “Separate Compilation for Standard ML.” SIGPLAN Conference on Programming Language Design and Implementation.
Apt, K. R., W. Marek, M. Truszczynski, and D. S. Warren (Eds.). 1999. The Logic Programming Paradigm: A 25-Year Perspective. New York: Springer-Verlag.
Backus, J. 1978. “Can Programming Be Liberated from the von Neumann Style? A Functional Style and Its Algebra of Programs.” Comm. ACM 21(8): 613–641.
Backus, J. W. et al. 1957. “The FORTRAN Automatic Coding System.” Proceedings of the Western Joint Computing Conference, pp. 188–198.
Backus, J. W. et al. 1963. “The FORTRAN II Compiler.” In [FORTRAN].
Barnes, J. G. P. 1980. “An Overview of Ada.” Software Practice and Experience 10, 851–887. Also reprinted in Horowitz [1987].
Barnes, D. W. W. 1977. “An Introduction to the Study of Programming Languages.” Cambridge, UK: Cambridge University Press.
Bergin, T. J. and R. G. Gibson. 1996. History of Programming Languages—II. New York: ACM Press and Reading, MA: Addison-Wesley.
Bird, R. T. E. W. and A. M. M. 1998. Introduction to Functional Programming. Englewood Cliffs, NJ: Prentice-Hall.
Birtwistle, G. M. (Ed.). 1979. High-Level Languages and Software Applications. New York: McGraw-Hill.
Birtwistle, G. M., O.-J. Dahl, B. Myhrhaug, and K. Nygaard. 1973. Simula Begin. Philadelphia: Auerbach.
Bishop, J. 1986. Data Abstraction in Programming Languages. Reading, MA: Addison-Wesley.
Björner, B. and O. N. Oest (Eds.). 1981. Towards a Formal Description of Ada. New York: Springer Verlag.
Black, D. 2009. “The Well-Grounded Rubyist.” Manning Publications.
Bobrow, D. G., L. G. DeMichiel, R. P. Gabriel, S. Keene, G. Kiczales, and D. A. Moon. 1988. “The Common Lisp Object System Specification.” ACM SIGPLAN Notices 23(9) (special issue).
Bobrow, D. G. and M. Stefik. 1983. The LOOPS Manual. Palo Alto, CA: Xerox Palo Alto Research Center.
Böhm, C. and G. Jacopini. 1966. “Flow Diagrams, Turing Machines and Languages with Only Two Formation Rules.” Comm. ACM 29(6), 471–483.
Booch, G. 1994. Object-Oriented Analysis and Design with Applications (Addison-Wesley Object Technology Series) Reading, MA: Addison-Wesley.
