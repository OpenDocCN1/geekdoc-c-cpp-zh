
**stopping rule.** A rule which causes *exploration* to stop, possibly before it generates the *true FSM*. For example, a rule might stop exploration when a certain number of *transitions* have been explored. Stopping rules are the simplest pruning strategy.

**strategy.** A function that selects which *action* to execute next during each step of *on-the-fly testing*. A strategy can be designed to achieve good *coverage*. A strategy may be random, memoryless, or adaptive.

**strengthen.** To add constraints, often by *conjunction*. Strengthening *enabling conditions* is a pruning technique. Contrast to *weaken*.

**structural coverage.** Coverage that measures execution of parts of the *model program*, such as method coverage or code branch coverage. Contrast to *behavioral coverage*.

**structural equality.** Where two variables are equal when they contain the same values. Structural equality is needed for state comparison. The data types defined in the modeling library use structural equality. Contrast to *reference equality*.

**system testing.** Testing that executes an entire *application* or an even larger level of *integration*. Contrast to *unit testing*.

**target state.** Next state.

**temporal property.** A property that is defined by a *scenario*, instead of a set of *states*. Temporal properties can be checked by *composition*.

**term.** A data structure used in the NModel framework to represent *actions*, *transitions*, *FSMs*, *coverage points*, *term labels*, etc.

**term label.** A *term* representation of an object ID.

**test.** (Noun) *Test case*, especially in xUnit.

**test case.** A run used for *testing*.

**test-driven development.** Where developers write *test cases* before they write code.

**test fixture.** In the xUnit framework, a class that contains *test methods*, which acts as a *test harness*.

**test harness.** Code that enables a *test runner* to execute an *implementation*. A test harness for the NModel framework is called a *stepper*.

**test method.** In the xUnit framework, a method that executes a *test case*.

**test run.** *Test case*.

**test runner.** An application that executes *test cases* and reports the results.

**test suite.** A collection of related *test cases*.

**tester action.** *Controllable action*.

**testing.** An *assurance method* that checks software by executing it. This book discusses *model-based testing*.

**time-out action**. An observable action that occurs after a wait action if the observation queue is empty. A time-out action is usually considered a conformance failure.

**trace**. A description of a run.

**transition**. The effect of executing an action. A transition is uniquely identified by the action, the current state before the transition, and the next state after the transition.

**transition coverage**. A measure of behavioral coverage that measures the number of transitions that have been executed. The postman tour achieves full transition coverage of a given FSM. Contrast to path coverage.

**traversal**. A run produced by tracing a path through the transitions of an FSM.

**triple**. A data record with three elements in order. The triple data type in the NModel library is a value type.

**true FSM**. The FSM that describes all of the runs of a model program. The FSM that is generated from a model program by exhaustive exploration. It is not feasible to generate the true FSM of a “infinite” model program; we can only generate an approximation instead. Contrast to scenario FSM.

**union**. A set that contains all the elements of two other sets. Or, the operation on two sets that returns their union.

**unit**. The smallest amount of software which is reasonable to test. In C#, the units are usually classes (or other types).

**unit testing**. Testing that executes some (perhaps just one) of the units from which a program is constructed. Contrast to system testing.

**update**. An assignment, or several.

**update rule**. Action method.

**unsafe state**. A state that violates an invariant.

**unwind**. To generate a less compact but possibly more useful representation from a more compact one. For example, to explore a model program to generate an FSM, or to traverse an FSM to generate a test suite.

**validate**. To show that a specification or model program expresses the intended behaviors.

**value array**. A data type in the NModel library which is similar to a C# array, but is immutable and uses structural equality. Value array is a compound value.

**value type**. A data type that uses structural equality and is immutable. The data types in the NModel library are value types because value types are needed to compare states.

**vertex**. (plural vertices) Node.

**wait action.** An internal action invoked when testing a reactive system, when there are no tester actions enabled and the observation queue is empty. A wait action may be followed by a time-out action.

**weaken.** To relax constraints, often by disjunction. Contrast to strengthen.

**wrapper.** A method that calls another method, but provides a different (usually shorter or simpler) list of parameters. Or, an API that consists of wrapper methods.

## Bibliography

- J.-R. Abrial. *The B Book: Assigning Programs to Meanings*. Cambridge University Press, 1996. ASM. Abstract State Machines, 2006. URL: http://www.eecs.umich.edu/~gasm/.

- R. Alur, C. Courcoubetis, and M. Yannakakis. Distinguishing tests for nondeterministic and probabilistic machines. In *STOC '95: Proceedings of the Twenty-Seventh Annual ACM Symposium on Theory of Computing*, pages 363–372, ACM Press, New York, NY, 1995.

- R. Alur, T. A. Henzinger, O. Kupferman, and M. Vardi. Alternating refinement relations. In *Proceedings of the Ninth International Conference on Concurrency Theory (CONCUR '98)*, volume 1466 of *Lecture Notes in Computer Science*, pages 163–178. Springer, 1998.

- M. Barnett, W. Grieskamp, L. Nachmanson, W. Schulte, N. Tillmann, and M. Veanes. Towards a tool environment for model-based testing with AsmL. In A. Petrenko and A. Ulrich, editors, *Formal Approaches to Software Testing, FATES 2003*, volume 2931 of *Lecture Notes in Computer Science*, pages 264–280. Springer, 2003.

- M. Barnett, R. Leino, and W. Schulte. The Spec# programming system: An overview. In M. Huisman, editor, *Construction and Analysis of Safe, Secure, and Interoperable Smart Devices: International Workshop, CASSIS 2004*, volume 3362 of *Lecture Notes in Computer Science*, pages 49–69. Springer, 2005.

- B. Beizer. *Software System Testing and Quality Assurance*. Van Nostrand Reinhold, New York, 1984.

- B. Beizer. *Software Testing Techniques*, 2nd edition. Van Nostrand Reinhold, New York, 1990.

- B. Beizer. *Black-Box Testing: Techniques for Functional Testing of Software and Systems*. John Wiley & Sons, 1995.

- R. V. Binder. *Testing Object-Oriented Systems: Models, Patterns, and Tools*. Addison-Wesley, 1999.

- A. Blass and Y. Gurevich. Background, reserve, and Gandy machines. In Proceedings of the 14th Annual Conference of the EACSL on Computer Science Logic, pages 1–17. Springer-Verlag, London, 2000.

- A. Blass and Y. Gurevich. Ordinary interactive small-step algorithms. I. ACM Transactions on Computation Logic, 7(2):363–419, April 2006.

- A. Blass, Y. Gurevich, L. Nachmanson, and M. Veanes. Play to test. In W. Grieskamp and C. Weise, editors, FATES, volume 3997 of Lecture Notes in Computer Science, pages 32–46. Springer, 2005.

- E. Börger and R. Stärk. Abstract State Machines: A Method for High-Level System Design and Analysis. Springer, 2003.

- C. Boyapati, S. Khurshid, and D. Marinov. Korat: Automated testing based on Java predicates. SIGSOFT Software Engineering Notes, 27(4):123–133, 2002.

- E. Brinksma and J. Tretmans. Testing transition systems: An annotated bibliography. In Summer School MOVEP’2K – Modelling and Verification of Parallel Processes, volume 2067 of Lecture Notes in Computer Science, pages 187–193. Springer, 2001.

- M. Broy, B. Jonsson, J.-P. Katoen, M. Leucker, and A. Pretschner, editors. Model-Based Testing of Reactive Systems, volume 3472 of Lecture Notes in Computer Science. Springer, 2005.

- C. Campbell, W. Grieskamp, L. Nachmanson, W. Schulte, N. Tillmann, and M. Veanes. Testing concurrent object-oriented systems with Spec Explorer (extended abstract). In FM 2005: Formal Methods, volume 3582 of Lecture Notes in Computer Science, pages 542–547. Springer, 2005a.

- C. Campbell and M. Veanes. State exploration with multiple state groupings. In D. Beauquier, E. Börger, and A. Slissenko, editors, 12th International Workshop on Abstract State Machines, ASM’05, March 8–11, 2005, Laboratory of Algorithms, Complexity and Logic, University Paris 12 – Val de Marne, Créteil, France, pages 119–130, 2005.

- C. Campbell, M. Veanes, J. Huo, and A. Petrenko. Multiplexing of partially ordered events. In F. Khendek and R. Dssouli, editors, 17th IFIP International Conference on Testing of Communicating Systems, TestCom 2005, volume 3502 of Lecture Notes in Computer Science, pages 97–110. Springer, 2005b.

- K. M. Chandy and J. Misra. Parallel Program Design: A Foundation. Addison-Wesley, 1988.

- E. M. Clarke, E. A. Emerson, and A. P. Sistla. Automatic verification of finite-state concurrent systems using temporal logic specifications. ACM Transactions on Programming Languages and Systems, 8(2):244–263, April 1986.

- E. M. Clarke, O. Grumberg, and D. Long. Verification tools for finite-state concurrent systems. In J. W. De Bakker, W.-P. De Roever, and G. Rozenberg, editors, A Decade of Concurrency, Reflections and Perspectives, volume 803 of Lecture Notes in Computer Science. Springer, 1994.
