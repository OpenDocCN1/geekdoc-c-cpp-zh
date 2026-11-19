measuring the complexity of, say, a single unit of software by how many test cases are necessary for entire coverage of the unit's input. Since this metric requires only knowledge of the external interfaces, this is an example of measuring the amount of black-box testing needed, the so-called boundary testing.

In white-box testing, the structure of the module's source code is used together with the module's specifications to guide the test cases used to test the module. A simple example of this approach would be a program that takes as its input a student's grades during a semester and a weighting scheme of how much each grade counts, and produces the student's semester letter grade as an output. Here, the test cases might be chosen to exercise the grade calculation and also to check for errors in data entry. Thus, it might be appropriate to separate testing for bad data (negative grades!) and output ranges for all of the possible output grades. This is often called equivalence partitioning, since many possible inputs would lead to the same output grade, and not all of them need to be tested.

We will illustrate both white-box and black-box testing methods in this chapter.

# 6.2 BLACK-BOX MODULE TESTING

We first consider the topic of black-box module testing. This testing method is based on a comparison of the software's performance on a test. Black-box testing requires several things, which are listed in Table 6.1. The first two items are generally available during the testing process. However, if they are not available, then there is no point in continuing to test, since we cannot tell if our results mean anything. We, thus, turn to the essential issue of selection of a set of test cases: a test suite.

The first thing to note about black-box testing is that, in general, exhaustive testing is impossible due to the complexity of arguments to software modules. It follows that most nontrivial software cannot be tested completely. Therefore, a compromise must be reached between the impossible goal of exhaustive testing and the desire to release an acceptable version of the software product within a reasonable time. This compromise is why software testing is often considered to be an art, not a science.

We now illustrate the issue that was raised in the previous paragraph. Consider for a moment the problem of testing a function that has a single Boolean argument. Clearly, there are only two possible test cases and, thus, exhaustive testing is possible for this function.

On the other hand, consider a function with a single integer argument. Because of the nature of computer arithmetic, there is a finite number of potential values for the

TABLE 6.1 Inputs to a Black-Box Test Plan of a Module

1. A module to be tested.
2. A set of specifications for the module's output on particular inputs.
3. A set of test cases to indicate that the module is correct. This set of test cases is usually created by the tester.
4. A method of comparing actual results with results expected from the module's specifications.
5. A method of storing test case results for further analysis.
6. A set of software tools to aid in automation of the testing process.