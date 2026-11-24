# Task 4: Implement test cases and test the application

+   1. In the Matrix Unit Test Project, open the MatrixTest class, and then examine the MatrixMultiplyTest1 method.
+   
+   The MatrixMultiplyTest1 method creates four matrices: matrix1, matrix2, expected, and actual. The matrix1 and matrix2 matrices are the input matrices that are passed to the MatrixMultiply method during the test. The expected matrix contains the expected result of the matrix multiplication, and the actual matrix stores the result of the MatrixMultiply method call. The method invokes the MatrixMultiply method before using a series of Assert statements to verify that the expected and actual matrices are identical.
+   
+   This test method is complete and requires no further work:
+   
+   * In Solution Explorer, expand the Solution Items folder, expand Matrix Unit Test Project, expand Test References, and then double-click MatrixText.cs.

+   2. Examine the MatrixMultiplyTest2 method.
+   
+   This method creates two compatible matrices, but matrix2 contains a negative value. This should cause the MatrixMultiply method to throw an exception.
+   
+   The MatrixMultiplyTest2 method is prefixed with the ExpectedException attribute, indicating that the test method expects to cause an ArgumentException exception. If the test does not cause this exception, it will fail.

+   3. Examine the MatrixMultiplyTest3 method.
+   
+   This method creates two incompatible matrices and passes them to the MatrixMultiply method, which should throw an ArgumentException exception as a result. Again, the method is prefixed with the ExpectedException attribute, indicating that the test will fail if this exception is not thrown.

+   4. Run all tests in the solution, and verify that all tests execute correctly:
+   
+   a. On the Build menu, click Build Solution.
+   
+   b. On the Test menu, point to Run, and then click All Tests in Solution.
+   
+   c. Wait for the tests to run, and then in the Test Results window, verify that all tests passed.