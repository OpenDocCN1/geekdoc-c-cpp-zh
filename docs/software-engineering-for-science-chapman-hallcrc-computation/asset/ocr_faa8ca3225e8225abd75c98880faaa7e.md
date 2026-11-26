Further a statistical oracle cannot decide whether a single test case has passed or failed [257].

+   8. Reference data sets: Cox et al. created reference data sets based on the functional specification of the program that can be used for black-box testing of scientific programs [258].

**Limitations:** When using reference data sets, it is difficult to determine whether the error is due to using unsuitable equations or due to a fault in the code.

# 7.3 Metamorphic Testing for Testing Scientific Software

Metamorphic testing (MT) is a testing technique that exploits the relationships among the inputs and outputs of multiple executions of the program under test. These relationships are called metamorphic relations (MRs). MT has been proven highly effective in testing programs that face the oracle problem, for which the correctness of individual output is difficult to determine [236, 259–263]. In this section we explain the MT process and its applications for testing scientific software.

# 7.3.1 Metamorphic Testing

Metamorphic testing (MT) was introduced by Chen et al. [264] as a way to test programs that do not have oracles. MT operates by checking whether a program under test behaves according to an expected set of properties known as metamorphic relations. A metamorphic relation specifies how a particular change to the input of the program should change the output. The following is the typical process for applying MT to a given program:

+   1. Identify an appropriate set of MRs that the program under test should satisfy.
+   
+   2. Create a set of initial test cases using techniques such as random testing, structural testing or fault based testing.
+   
+   3. Create follow-up test cases by applying the input transformations required by the identified MRs in Step 1 to each initial test case.
+   
+   4. Execute the corresponding initial and follow-up test case pairs to check whether the output change complies with the change predicted by the MR. A run-time violation of a MR during testing indicates a fault or faults in the program under test.

Since metamorphic testing checks the relationship between inputs and outputs of multiple executions of the program being tested, this method can be used when the correct result of individual executions are not known.