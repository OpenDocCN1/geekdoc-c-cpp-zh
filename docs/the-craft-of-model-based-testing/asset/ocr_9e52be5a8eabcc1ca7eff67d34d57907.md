Notice that these are “concretized” test cases with actual values for the client’s age, at fault claims, student, and nonDriver status. The test cases in Table 14.1 are equivalent to a form of equivalence class testing (see [Jorgensen 2014]).

To conclude, Yet can generate as many test cases as desired by the user. Here the goal was to cover each line of the decision table and to cover each valuation in the decision tree. This set of test cases is extensible and mainly depends on the test objectives to be covered. The decision to cover one aspect or the other of the model is made by the user, commonly based on cost and risk mitigation.

# 14.3 Garage Door Controller Results Using CertifyIt

The CertifyIt tool accepts as input an MBT model, represented by a class diagram, to model the structure of the system under test, and an MBT behavioral modeling language description, such as simplified OCL expressions in the form of pre/postconditions of class operations to model the system’s behavior. Before modeling begins, it is necessary to identify a set of appropriate (to the SUT) test objectives and test selection criteria. The quality of the generated test cases is largely determined by these early choices.

In the CertifyIt process, good practice includes building a Test Objectives Charter (TOC) for the identified test objectives. The TOC will represent the test objectives using two tags: REQ—a high-level requirement identifying the objective and AIM—a refinement of the requirement (see Table 14.3). The TOC for the Garage Door Controller is based on the table of events and states in Table 14.2 and the specification description in Chapter 13.

More concretely, the TOC of the Garage Door Controller, illustrated in Table 14.3, contains the four high-level input events (from Table 14.2) represented

| Input Events | Output Events (Actions) | States |
| :--- | :--- | :--- |
| e1: Control signal | a1: Start drive motor down | s1: Door up |
| e2: End of down track reached | a2: Start drive motor up | s2: Door down |
| e3: End of up track reached | a3: Stop drive motor | s3: Door stopped going down |
| e4: Laser beam interruption | a4: Reverse motor down to up | s4: Door stopped going up |
| | | s5: Door closing |
| | | s6: Door opening |