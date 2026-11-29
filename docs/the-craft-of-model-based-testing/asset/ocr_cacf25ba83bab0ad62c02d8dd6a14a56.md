# ## 20.3.1 About MISTA

Acquiring MISTA is simple: go to the developer's website, http://cs.boisestate.edu/~dxu/research/MBT.html, and click the MISTAv1.0 download link to download a zip file of the program. Then simply extract the folder from the zip file in the desired location. No licensing is specified in any of the documentation for the tool.

# ### 20.3.1.1 MISTA Environment

MISTA is a Java jar application. The documentation does not specify if there are any version requirements for Java. The tool itself provides a GUI that allows users to produce the models, a spreadsheet-like editor to textually make the models, options to enter helper code for test code generation and test tree generation. It also allows the user map portions of the model to the constructs used for test code generation. The graphical editor for model development is based on of PIPE3 (Platform Independent Petri Net Editor).

# ### 20.3.1.2 MISTA Capabilities

One useful feature of the tool is model verification. The tool will check to make sure that all states and transitions in a model can be reached, given the initial and goal state. This allows the user to have confidence that the model is correct. The tool also allows for Petri nets to be simulated to make sure the model works as expected. Generating test cases in the tool is as simple as picking the test coverage decided and then clicking a 'Generate Test Code' button. The tool provides a wide variety of test coverage options and criteria. Below is the list of criteria taken from the user manual:

+   - **Reachability tree coverage**: MISTA first generates the reachability graph of the function net with respect to all given initial states and, for each leaf node, creates a test from the corresponding initial state node to the leaf.
+   - **Reachability + invalid paths (weak paths)**: MISTA generates an extended reachability graph—for each node, MISTA also creates child nodes of invalid firings (they are leaf nodes). A test from the corresponding initial marking to such a leaf node is called a dirty test.
+   - **Transition coverage**: MISTA generates tests to cover each transition.
+   - **State coverage**: MISTA generates tests to cover each state that is reachable from any given initial state. The test suite is usually smaller than that of reachability tree coverage because duplicate states are avoided.
+   - **Depth coverage**: MISTA generates all tests whose lengths are no greater than the given depth.
+   - **Random generation**: MISTA generates tests in a random fashion. The parameters used as the termination condition are the maximum depth of tests and the maximum number of tests. When this menu item is selected, the user will be asked to set up the maximum number of tests to be generated. The actual