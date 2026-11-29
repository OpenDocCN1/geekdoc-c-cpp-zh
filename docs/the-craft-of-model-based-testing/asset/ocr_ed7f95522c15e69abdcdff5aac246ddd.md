number of tests is not necessarily equal to the maximum number because random tests can be duplicated.

+   Goal coverage: MISTA generates a test for each given goal that is reachable from the given initial states. Before generating tests for this coverage, you should verify goal reachability to see if they are reachable. Typically, the firing sequences that reach the given goals will be transformed into tests.

+   Assertion counterexamples: MISTA generates tests from the counterexamples of assertions that result from assertion verification. Before generating tests, the user may verify assertions to see if the specified assertions have counterexamples.

+   Deadlock/termination states: MISTA generates tests that reach each deadlock/termination state in the function net. A deadlock/termination state is a marking under which no transition can be fired. Test generation makes use of the result of “Check for Deadlock/Termination States”.

+   Given sequences: MISTA generates tests from the firing sequences in a given file (e.g., the log file of simulation or online testing under the same folder as the MID file). The file is specified by a “SEQUENCES” annotation. Make sure all the firing sequences in the file were created from the same version of the function net; otherwise test generation may fail.

# 20.3.1.3 Learning to Use MISTA

The learning curve for MISTA depends on two things. First, the user’s familiarity with Petri nets and/or finite state machines. Second, becoming familiar with the MISTA environment itself. Not having knowledge of the first requirement raises the curve significantly. Though well developed, the MISTA environment itself can be somewhat challenging. The tools to make the models, while relatively simple, can be somewhat cumbersome. For example to rotate a transition, after adding it, you must right-click the transition, click edit, then select the relative amount you want to rotate by from a drop-down menu, and then apply it. Fortunately it comes with two documents, MISTA in a nutshell and the MISTA user’s manual, which are very helpful. There are sections on varying types of Petri nets that the user can utilize in the environment. The user manual is only 56 pages, a good indication of the relative simplicity of the tool, especially when compared to commercial model-based testing tools. One plus is that the tool provides tutorial type projects that can be opened to assist with learning about Petri nets about the tool.

# 20.3.2 Using MISTA

# 20.3.2.1 The Garage Door Controller

MISTA is best suited to the Garage Door Opener problem—it is overkill for the Insurance Premium Problem. We chose to make both a finite state machine and a Petri net version of the example to explore the functionality of the tool. For the