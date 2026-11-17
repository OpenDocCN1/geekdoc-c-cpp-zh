+   * ExREtoFAconvertNFA.hs

The execution file for this example uses multiple methods to test input strings against the resulting structure from each point in the conversion process. The key distinctions are that some methods track the set of reachable states simultaneously, accepting when any reachable state would accept, and other methods make a separate recursive call for all branches. The branching method is prone to infinite loops. The fact that REs and NFAs branch, while the end result, DFAs, do not branch, illustrates why this conversion is usually performed. Files:

+   * ExREtoFAexecution.hs

In the main program for this example, these execution methods are ordered and displayed. Extensive use is made of basic operations in the IO monad, and this file can serve as an example for that as well, particularly the need to flush buffers after writes which do not end in a newline. Files:

+   * ExREtoFAmain.hs

# ## Solving 2CNFs in Linear Time

The final example, currently, is an abbreviated demonstration of list comprehensions and the 'data' type declaration. The program solves boolean equations in conjunctive normal form with two variables each, also called 2CNF. This is widely known as a special case of the NP-Hard CNF problem. The files:

+   * Example2CNF.hs

The source code for this example indicates several ways to expand on it.

# ## In Closing

There are some extremely complex graph algorithms that I would like to provide as examples. For now, I'm done here. Thanks for reading all of this.

Eric Etheridge, etherson@yahoo.com