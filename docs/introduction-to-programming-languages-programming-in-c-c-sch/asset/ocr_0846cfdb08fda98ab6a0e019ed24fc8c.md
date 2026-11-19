• login(userName, pwd);
• selectLeave(name) ... selectLeave(namen);
• buildTest(testName);
• logout();

2. testGiving(testName);
• login(userName, pwd);
• takeTest(testName);
• gradeTest(testName, grade);
• enterGrade(roster, testName, grade);
• logout();

3. reportGrade(roster, key1, key2, key3);
• login(userName, pwd);
• sort(roster);
• display(roster, range);
• logout();

10. Figure 6.31 shows the component architecture model of an online bookstore.

![](bbox=[0.17, 0.44, 0.82, 0.67])

Figure 6.31. Components of an online bookstore.

+   10.1 Use a process specification language, such as BPEL4WS, PSML-S, WSFL, or C# to define the flow of the bookstore.
+   
+   10.2 Find existing services on the Internet, where possible, and bind the services into your process model to perform required functions.
+   
+   *10.3 Use a verification tool to check the properties of your process model, such as completeness, consistency, reachability, deadlock, etc.
+   
+   *10.4 Use a test case generation tool to generate test cases and apply the test cases to test your program.
+   
+   *10.5 Apply a reliability model to evaluate the reliability of your program based on the test data.