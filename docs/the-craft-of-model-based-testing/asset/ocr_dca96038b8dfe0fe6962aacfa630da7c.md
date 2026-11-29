Chapter 8. Is it likely that a customer would offer use cases such as EEUC-SA-1? Possibly, based on past experience, but this would be a challenge in an agile development.

# 1.3 Test Cases

There are two fundamental forms of a test case—abstract and real (some parts of the MBT community refer to the latter as “concrete test cases”). An abstract test case can usually be derived from a formal model; what makes it “abstract” is that the inputs are usually expressed as variables. A real (concrete) test case contains actual values of input variables and values of expected output values. Both forms should include pre- and post-conditions.

# 1.4 An Architecture for Test Case Execution

Figure 1.1 sketches a generalized architecture for automated test case execution. It is based on a system my team developed for regression testing of telephone switching systems in the early 1980s. The computer houses the overall test case processor, which controls and observes test case execution. Test cases are expressed in a simple language that can be executed interpretively. The language consists of CAUSE and VERIFY statements that refer to the port boundary of the SUT. A CAUSE statement typically has parameters that refer to port input events and the devices where they occur (these may have additional parameters). Similarly, VERIFY statements refer to expected port output events. In a telephone SUT, we might have the following two statements in a test case:

```
CAUSE InputDigit(9) on Line12
VERIFY DigitEcho(9) on Line12
```

In these statements, InputDigit refers to a parameterized port input event that occurs on the device named Line12 and a port output event that occurs on the

![](bbox=[0.22, 0.75, 0.78, 0.88])

Figure 1.1 A generic test execution architecture.