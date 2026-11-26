range of conditions (typically using data from experiments). Acceptance/validation tests are usually applied at the system level.

Acceptance tests are contrasted from the other types of tests defined here in that their focus is on user-level requirements for specific customers of the software. All other types of tests are owned by the software package itself.

**No-change tests or characterization tests** simply compare current observable output from the code to some “gold standard” output, typically produced by a previous version of the software. For CSE numerical codes, examples include comparing the number of iterations and/or the final solution (e.g., on a mesh) to previous outputs for a set of generic test problems. When floating-point computations are involved (see Section 4.5.1), a no-change test necessarily becomes a **bounded-change test** which compares the test output $v_1$ to a previous gold standard result $v_2$ but allows for a bounded difference error ($v_1, v_2) \le tol$ using some error norm and a tolerance. Note that the term no-change test may be used to imply a bounded-change test with a non-zero tolerance when floating point computations are involved. If such a test requires a zero error tolerance (i.e., binary compatibility), then it will be noted as such.

The key difference between a no-change test and a verification test is that it is not clear if the code is correct by just looking at the output of a no-change test. One has to independently “verify” the gold standard output.

**Performance tests** focus on the runtime and resource utilization of the software in question. Examples of performance tests include CPU time, CPU cycles, scalability to larger problem sizes, or more MPI processors, etc. This category of test is largely orthogonal to the previously discussed types, i.e., all verification, validation, and no-change tests can pass but the code can run 10 times slower.

Performance tests described here are specifically designed to measure the performance of a particular piece of code or subsystem as opposed to putting a timer around an existing generic test, or running some analysis tool for memory usage error detection or code coverage. Performance tests can be written at the unit, integration, or system level.

# 4.2.3 Organization of Tests

Beyond having a set of tests that provides adequate confidence in the code base, it is also highly recommended that a software project adopt policies and tools that organize test subsets logically and assist in test execution and result analysis.

**A regression test suite** is a set of tests that helps to check that a code is not losing capabilities and behaviors that it had in previous versions of the code (i.e., the code is not “regressing”). Any of the above types of tests (i.e., verification, acceptance, no-change, performance) and granularity of tests (i.e., unit, integration, system-level) as well as different types of test analysis/tools can be included in a regression test suite.