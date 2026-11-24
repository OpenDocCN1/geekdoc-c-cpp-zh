# White box testing

Test cases in white box testing are designed based on program logic. White box testing is also known as structural testing or logic-driven testing.

# Black box testing

Black box testing examines functionality of a program through function tests. It is also known as functional testing.

![](bbox=[0.705, 0.121, 0.895, 0.193])

Figure 7.26: Methods of testing.

# 7.2.2.6 Basic approaches to test case design

As shown in Figure 7.27, white-box and black-box testing use many concrete methods of test case design, where each of them produces a special set of test cases. Using one of these methods cannot test programs comprehensively, so we often use a combination of them to design test cases in real-life projects.

| White box testing | Logic coverage | We must test both true and false branches for logical values |
| | Path testing | All independent paths in each module should be executed at least once |
| Black box testing | Equivalence partitioning | We divide all possible input data into several classes, and select a few typical data from each class as test cases |
| | Boundary value analysis | We select valid and invalid boundary values as test cases |
| | Error guessing | We list all possible errors and special cases that are error-prone of a program, and select test cases based on them |
| | Cause-effect graph | It is an approach that takes combinations of input cases and constraints between input conditions into consideration |

Figure 7.27: Basic techniques of test case design.

# 7.2.2.7 Order of testing

We can also divide testing methods into two categories based on the order of testing: bottom-up testing and top-down testing as shown in Figure 7.28.

| Bottom-up testing | We first test modules on the lowest level, then modules on a higher level, and finally the main module |
| Top-down testing | We first test the main module, then modules it calls, and finally modules on the lowest level |

Figure 7.28: Order of testing.