+   4. Correct Answers: A, B, and D
+   
+   A. Correct: You must run advanced cluster preparation on all nodes that will participate in the failover cluster instance.
+   
+   B. Correct: You must run advanced cluster preparation on all nodes that will participate in the failover cluster instance.
+   
+   C. Incorrect: You run advanced cluster completion only on the node that has control of the shared disk resource. Because SQL-B has control of this resource, you should not run this process on SYD-A.
+   
+   D. Correct: You run advanced cluster completion only on the node that has control of the shared disk resource.

# Lesson 2

+   1. Correct Answer: C
+   
+   A. Incorrect: You can enable AlwaysOn Availability Groups by using either SQL Server Configuration Manager or PowerShell. You cannot perform this task by using SQL Server Management Studio.
+   
+   B. Incorrect: You can enable AlwaysOn Availability Groups by using either SQL Server Configuration Manager or PowerShell. You cannot perform this task by using SQL Server Installation Center.
+   
+   C. Correct: You can enable AlwaysOn Availability Groups by using either SQL Server Configuration Manager or PowerShell.
+   
+   D. Incorrect: You can enable AlwaysOn Availability Groups by using either SQL Server Configuration Manager or PowerShell. You cannot perform this task by using SQL Server Data Tools.

+   2. Correct Answer: A
+   
+   A. Correct: You use the Switch-SqlAvailabilityGroup cmdlet to perform manual availability group failover.
+   
+   B. Incorrect: You use the New-SqlHadrEndpoint cmdlet to create a mirroring endpoint for AlwaysOn Availability Groups. You use the Switch-SqlAvailabilityGroup cmdlet to perform manual availability group failover.
+   
+   C. Incorrect: You use the New-SqlAvailabilityGroupListener cmdlet to create a new availability group listener. You use the Switch-SqlAvailabilityGroup cmdlet to perform manual availability group failover.
+   
+   D. Incorrect: You use the Enable-SqlAlwaysOn cmdlet to enable AlwaysOn an instance. You use the Switch-SqlAvailabilityGroup cmdlet to perform manual availability group failover.