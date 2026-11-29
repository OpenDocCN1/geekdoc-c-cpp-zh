
```
// Test suite
machine GarageDoorMBTTestSuite() : Main where ForExploration = true,
    TestEnabled = true
{
    construct test cases
    where strategy = "ShortTests"
    for GarageDoorModel()
}
```

### 20.2.2.4 Tool Execution

With the Spec Explorer project completed as described above, the tester can explore and analyze the behavior of the model. The "Exploration Manager" screen shows the machines defined in the Cord file.

From the "Exploration Manager," right-click on a machine that is "Test Enabled" to generate test cases (the code will be saved in the Unit Test project).

This is an example of unit test code automatically generated from the model:

```
#region Test Starting in S0
[Microsoft.VisualStudio.TestTools.UnitTesting.TestMethodAttribute()]
public void GarageDoorMBTTestSuiteS0() {
    this.Manager.BeginTest("GarageDoorMBTTestSuiteS0");
    this.Manager.Comment("reaching state \\S0\\");
    this.Manager.Comment("executing step \\call ControlDevice.ButtonPressed()\\");
    GarageDoorMBT.Implementation.GarageDoorImplementation.ControlDevice_ButtonPressed();
    this.Manager.Comment("reaching state \\S1\\");
    this.Manager.Comment("checking step \\return ControlDevice.ButtonPressed()\\");
    this.Manager.Comment("reaching state \\S10\\");
    this.Manager.Comment("executing step \\call ControlDevice.ButtonPressed()\\");
    GarageDoorMBT.Implementation.GarageDoorImplementation.ControlDevice_ButtonPressed();
    this.Manager.Comment("reaching state \\S15\\");
    this.Manager.Comment("checking step \\return ControlDevice.ButtonPressed()\\");
    this.Manager.Comment("reaching state \\S20\\");
    this.Manager.Comment("executing step \\call ControlDevice.ButtonPressed()\\");
    GarageDoorMBT.Implementation.GarageDoorImplementation.ControlDevice_ButtonPressed();
    this.Manager.Comment("reaching state \\S25\\");
    this.Manager.Comment("checking step \\return ControlDevice.ButtonPressed()\\");
    this.Manager.Comment("reaching state \\S30\\");
    this.Manager.EndTest();
}
#endregion
```

The test cases can be run against the implementation class, or they can be exported into a separate Unit Test project and run against the actual application. The latter will require a minor adaption due to the potentially different namespaces and class names.

### 20.2.3 General Comments

Installing Spec Explorer is trivial and requires very few “clicks” in the installation wizard. The learning process takes some time, though. From a tester’s point of view, the level of abstraction of the application to model may not be quite clear at the beginning. Once this is understood, creating the model with the code does not take too much time (the code itself can be very small). It also takes some time to understand the concepts of “machine” and “rule.” After that, the creation of the model and the cord scripts becomes fairly easy (proportional to the complexity of the model).

Spec Explorer is simple to use and fairly intuitive. Documentation is available online on MSDN, as well as a couple of tutorials/examples. A developer can model an application by creating the code that is just enough to represent the main behavior of the application. From a tester’s perspective, though, it may take some time to understand the level of abstraction in Spec Explorer, and it may take a couple of “attempts” before seeing a state machine diagram that corresponds to the intended behavior of the model. In conclusion, Spec Explorer is a very powerful tool for Model Based Testing as it allows testers to generate test cases from a model of an application.

This section is derived from a report by Grand Valley State University graduate students Khalid Alhamdan, Frederic Paladin, Saheel Sehgal, and Mike Steimel.

## 20.3 MISTA

MISTA (for Model-Based Integration and System Test Automation) was developed at Boise State University in Idaho. It is available at no charge for academic use and is also available commercially. It uses lightweight high-level Petri nets as a visual modeling notation. Test models can be animated and verified. MISTA generates executable test code from a test model in Java, C, C++, C#, VB, or HTML and/or test engines JUnit, NUnit, and Selenium [Binder 2012].

### 20.3.1 About MISTA

Acquiring MISTA is simple: go to the developer's website, http://cs.boisestate.edu/~dxu/research/MBT.html, and click the MISTA v1.0 download link to download a zip file of the program. Then simply extract the folder from the zip file in the desired location. No licensing is specified in any of the documentation for the tool.

### 20.3.1.1 MISTA Environment

MISTA is a Java jar application. The documentation does not specify if there are any version requirements for Java. The tool itself provides a GUI that allows users to produce the models, a spreadsheet-like editor to textually make the models, options to enter helper code for test code generation and test tree generation. It also allows the user to map portions of the model to the constructs used for test code generation. The graphical editor for model development is based on PIPE3 (Platform Independent Petri Net Editor).

### 20.3.1.2 MISTA Capabilities

One useful feature of the tool is model verification. The tool will check to make sure that all states and transitions in a model can be reached, given the initial and goal state. This allows the user to have confidence that the model is correct. The tool also allows for Petri nets to be simulated to make sure the model works as expected. Generating test cases in the tool is as simple as picking the test coverage desired and then clicking a 'Generate Test Code' button. The tool provides a wide variety of test coverage options and criteria. Below is the list of criteria taken from the user manual:

- **Reachability tree coverage**: MISTA first generates the reachability graph of the Petri net with respect to all given initial states and, for each leaf node, creates a test from the corresponding initial state node to the leaf.
- **Reachability + invalid paths (weak paths)**: MISTA generates an extended reachability graph—for each node, MISTA also creates child nodes of invalid firings (they are leaf nodes). A test from the corresponding initial marking to such a leaf node is called a dirty test.
- **Transition coverage**: MISTA generates tests to cover each transition.
- **State coverage**: MISTA generates tests to cover each state that is reachable from any given initial state. The test suite is usually smaller than that of reachability tree coverage because duplicate states are avoided.
- **Depth coverage**: MISTA generates all tests whose lengths are no greater than the given depth.
- **Random generation**: MISTA generates tests in a random fashion. The parameters used as the termination condition are the maximum depth of tests and the maximum number of tests. When this menu item is selected, the user will be asked to set up the maximum number of tests to be generated. The actual number of tests is not necessarily equal to the maximum number because random tests can be duplicated.
- Goal coverage: MISTA generates a test for each given goal that is reachable from the given initial states. Before generating tests for this coverage, you should verify goal reachability to see if they are reachable. Typically, the firing sequences that reach the given goals will be transformed into tests.
- Assertion counterexamples: MISTA generates tests from the counterexamples of assertions that result from assertion verification. Before generating tests, the user may verify assertions to see if the specified assertions have counterexamples.
- Deadlock/termination states: MISTA generates tests that reach each deadlock/termination state in the Petri net. A deadlock/termination state is a marking under which no transition can be fired. Test generation makes use of the result of “Check for Deadlock/Termination States”.
- Given sequences: MISTA generates tests from the firing sequences in a given file (e.g., the log file of simulation or online testing under the same folder as the MID file). The file is specified by a “SEQUENCES” annotation. Make sure all the firing sequences in the file were created from the same version of the Petri net; otherwise test generation may fail.

### 20.3.1.3 Learning to Use MISTA

The learning curve for MISTA depends on two things. First, the user’s familiarity with Petri nets and/or finite state machines. Second, becoming familiar with the MISTA environment itself. Not having knowledge of the first requirement raises the curve significantly. Though well developed, the MISTA environment itself can be somewhat challenging. The tools to make the models, while relatively simple, can be somewhat cumbersome. For example to rotate a transition, after adding it, you must right-click the transition, click edit, then select the relative amount you want to rotate by from a drop-down menu, and then apply it. Fortunately it comes with two documents, MISTA in a nutshell and the MISTA user’s manual, which are very helpful. There are sections on varying types of Petri nets that the user can utilize in the environment. The user manual is only 56 pages, a good indication of the relative simplicity of the tool, especially when compared to commercial model-based testing tools. One plus is that the tool provides tutorial type projects that can be opened to assist with learning about Petri nets and the tool.

### 20.3.2 Using MISTA

### 20.3.2.1 The Garage Door Controller

MISTA is best suited to the Garage Door Opener problem—it is overkill for the Insurance Premium Problem. We chose to make both a finite state machine and a Petri net version of the example to explore the functionality of the tool. For the
