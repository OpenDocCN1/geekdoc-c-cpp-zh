# Figure 1. The workflow of the automatic bypass testing via InputValidator

![](bbox=[0.28, 0.15, 0.7, 0.34])

testing a Small Text Information System (STIS) which contained only eight JSPs that processed parameterized requests. InputValidator is a value-level bypass testing tool that extends HTTPUnit to ease this construction burden. The workflow of the automated bypass testing, as implemented by InputValidator, is described and illustrated in Figure 1. Through a GUI, testing engineers can now simplify the testing process by entering the target URI, the expected return URI and the test data without touching any test code. Further, when compared to Tappenden et al's (2005) approach, there are a number of significant enhancements present in the new InputValidator tool: (1) the automatic evaluation of the results; and (2) the ability to apply regular expressions to simulate the returned URI. Table 1 shows the comparison of major functionalities of HTTPUnit and InputValidator when used as automatic bypass testing support systems.

# Table 1. The comparison of major features implemented in HTTPUnit and InputValidator

| Functionality/Concerns | Test via HTTPUnit | Test via InputValidator |
| :--- | :--- | :--- |
| Generate test data | manually | manually |
| Parse form parameters | manually | automatically |
| Create test cases | manually | automatically |
| Accept test data | In test code | Via GUI |
| Create HTTP request | In test code | Via GUI |

# Parsing Form Parameters Using InputValidator

First, users input the target URI to which the GET or POST HTTP test requests will be sent. A HTML Parser then searches through the specified URI to find all of the forms and their parameters. The results of this search are listed in the Test Suite Frame. For example, if there are two forms in the target HTML page, two test-suite frames (Figure 2A) will be created with the same name as the forms. The user can then double click one of the test suites to open the main window. In the main window (Figure 2B), users can input the prepared test data for each parameter or input a regular expression to specify a generic test pattern. A simple click on Build test cases generates the specified test cases without the user being required to generate any test code.

# Preparing Test Data and Generating Test Cases Using InputValidator

To test the robustness of the server by value level bypass testing, many kinds of invalid data need to be created, for example:

+   1. System reserved, or non-alphabetic, characters in a string as part of the SQL query;