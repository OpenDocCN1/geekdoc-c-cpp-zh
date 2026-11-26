Table 5.1: Detected Code Faults Classified by Severity.

| Severity | Count |
|---|---|
| Low | 6 |
| Moderate | 13 |
| High | 9 |
| Fatal | 8 |
| Total | 36 |

the cause of the failure can be identified and rectified. This build procedure ensures that software with detected faults will not be distributed to beta testers and users.

The regression testing procedure at ESG was first applied to the nightly build on May 24, 2012. In the time between implementing our regression testing procedure and the writing of this chapter (November 1, 2015) there have been a total of 114 regression test failures. 36 of these failures were due to code faults—Table 5.1 lists the 36 failed related failures in four categories of severity. The other 78 failures were due to unavoidable and/or expected losses of reproducibility. 77 were due to improvements in the code and one was due to a compiler update.

# 5.3.1 Building the Tools

As described in the Introduction, regression tests should be automated for easy execution and evaluation. Third-party tools are available to help with test automation, but ESG decided to develop in-house testing tools for three reasons.

+   1. The existing code was not designed or built to be used with automated testing in mind and was, therefore, difficult to pull apart and link with third-party libraries.
+   
+   2. The outputs of seismic data processing can be extensive and varied—we currently check 140 different output fields for each test. This requires a test evaluation system that is flexible and which can provide much more detailed information than a simple pass/fail result. Using ESG software leverages existing data manipulation routines to evaluate the outputs.
+   
+   3. The software reads from and writes to proprietary binary files and databases which are most easily read and parsed by ESG routines.