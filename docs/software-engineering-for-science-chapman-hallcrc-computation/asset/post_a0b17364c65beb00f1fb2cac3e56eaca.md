
from Kanewala and Bieman [198] surveys much of this work—but much of this testing research is still in its infancy: a clear set of best practices for testing scientific software still needs to be identified. This chapter intends to show that regression testing should be one of the techniques included in this set of best practices.

Note that readers who are interested in learning more about software testing techniques that are not specific to scientific software should consult reference books by Myers [200] and Beizer [192].

## 5.1.2 Reproducibility

For a scientific result to be considered trustworthy it is necessary that it be reproducible. It should be possible, at least in theory, to reproduce any scientifically valid result by following the same procedure that was used to produce the result in the first place. Reproducible results are more trustworthy because they can be independently verified, and they are more widely and deeply understood by the scientific community. Reproducible results are also important in that they act as a starting point for further research. Donoho et al [193] offer an excellent summary of the importance of reproducibility in computational science. They write, “The prevalence of very relaxed attitudes about communicating experimental details and validating results is causing a large and growing credibility gap. It’s impossible to verify most of the results that computational scientists present at conferences and in papers... Current computational science practice doesn’t generate routinely verifiable knowledge.”

Admittedly, Donoho et al have a broad view of reproducibility in mind—they would like to see it become common practice for researchers to publish their codes and data sets with their articles so that other scientists can test the codes and results for themselves. It is a laudable and ambitious goal. The goal of this chapter is more modest: here the aim is simply to show that regression testing is a very powerful and important tool to aid in the ongoing development of scientific software that produces reproducible results. To that end, this chapter will use a less broad definition of reproducibility: let us say that software can be described as giving reproducible results if, for a specific, fixed set of inputs, it gives a corresponding, fixed set of outputs even as the software is modified and distributed.

In some simple contexts software reproducibility is trivial to achieve: computers are designed to be deterministic machines and, unless faulty, should always compute the same result provided that the initial state and operational environment are constant. However, in most real-world contexts the initial state and operational environment are not constant.

Broadly speaking, there are three main reasons that software reproducibility is lost:

- 1. A developer unintentionally changes the behavior of the software, that is, someone introduces a code fault (a “bug”). This kind of change may go undetected, but is never desired. Testing is used to help detect these faults, and once detected, such faults can be fixed.

- 2. The platform used to compile or execute the software changes. For example, the software might be run on a new piece of hardware, run in a different operating system, or built using a different compiler. The resulting change in the output is usually not desirable but is generally unavoidable. Testing is used to help quantify the magnitude of the change and to mitigate the risk of unacceptable inaccuracy.

- 3. The behavior of the software intentionally changed to meet new requirements—perhaps to improve its accuracy. In this case a change is desired, and testing can help to track and quantify the magnitude of the improvement.

It should be noted that a rudimentary form of software reproducibility can be achieved by keeping old versions of software in a historical archive or version control system. By running the archived version in a controlled execution environment it is often possible to reproduce historic results. However, there are two downsides to this approach to achieving reproducibility. First, having an old version of the software is not generally sufficient: it is also necessary to be able to reproduce the execution environment in which the software was originally run—that may not be possible if the hardware, operating system, or workflow engine has changed. Second, this kind of version stamping does little to show how the outputs of the software have evolved over time.

A better solution is to use regression tests. Regression testing offers a convenient and powerful way to measure software output over time, and can, therefore, help scientists track software reproducibility over time. Because reproducibility is continuously monitored, even in the presence of software change, regression testing allows for software to be trusted even as it evolves to work in new environments and on new problems.

## 5.1.3 Regression Testing

At its core the idea behind regression testing is quite simple, even obvious: sets of automated tests with known results are applied to a piece of software on a regular schedule in order to identify those occasions when the software output differs from the historic reference values. There are a few key characteristics of the regression tests discussed in this chapter that distinguish them from other kinds of tests:

- 1. Regression tests are mainly designed to measure reproducibility rather than accuracy. That is, a regression test tells a tester how much the output from that test differs from the historic output, but it does not tell the tester how much the output differs from the true value². This differs from scientific validation tests that measure accuracy by comparing the outputs with accepted “true” values.

- 2. Regression tests should be automated to run in a way that requires little to no human intervention. Automation allows large test sets to be run and evaluated with minimal effort in a way that is consistent over time. This is different from ad hoc verification tests that may be run by the developer during development activities.

- 3. Regression tests are usually lightweight tests that are chosen to run as quickly as is reasonably achievable while maintaining an acceptably high level of code coverage. That is, the goal of regression testing is to exercise the code, not to stress test the hardware or check the science. This differs from stress tests and from many validation tests. Note that other types of tests–e.g., unit tests–may also be lightweight.

- 4. Usually the tests are designed to test integrated software systems rather than focusing on isolated routines. This differs from unit tests that are coded alongside individual routines.³ There is, however, some overlap between regression tests and unit tests: some regression tests may be focused on specific modules, and a suite of unit tests can be run as a valuable part of a regression testing procedure.

Regression tests, like most traditional software tests, are often evaluated on a pass/fail basis where a failure is understood to have occurred when the output from a test differs from the historical output for that test. However, it is important to note that simple binary pass/fail evaluation can easily be generalized to a nearly continuous set of scores by using a more advanced metric—such as relative error—to compare the current and historical outputs. In fact, because of the tolerance problem, such a generalization is often essential when one is testing scientific software.

## 5.2 Testing Scientific Software

### 5.2.1 The Oracle and Tolerance Problems

For any non-trivial piece of scientific software it is often very difficult or impossible for a scientist to predict precisely the output a test should

3. Unit tests are generally written in a context where the programmer can determine the expected result ahead of time, thus allowing them to hard-code the correct test result directly into the test. Integration and regression tests of scientific software, on the other hand, usually involve a level of complexity such that the expected output cannot be predicted and must be measured either from an external source (for a validation test) or from the output of the program itself (for a regression test).
