+   c. All the types in the assembly are running as SecurityTransparent code
+   d. All the types in the assembly are running as SecuritySafeCritical code
+   e. All the types in the assembly are running as SecurityCritical code

8. You downloaded a .NET assembly from an Internet Website to your local computer. You run the code directly on the local computer. Which of the following statements are true for the assembly? (Choose all that apply.)

+   a. The assembly is fully trusted
+   b. The assembly is partially trusted
+   c. All the types in the assembly are running as SecurityTransparent code
+   d. All the types in the assembly are running as SecuritySafeCritical code
+   e. All the types in the assembly are running as SecurityCritical code

9. You are developing an application that doesn't need to access protected resource. You want to ensure that your code is never used to accidentally or maliciously accesses protected resources. What should you do to accomplish this?

+   a. Apply the following attribute to the assembly
+   [assembly: SecurityTransparent()]
+   b. Apply the following attribute to the assembly
+   [assembly: SecurityCritical()]
+   c. Apply the following attribute to the assembly
+   [assembly: SecuritySafeCritical()]
+   d. Apply the following attribute to the assembly
+   [assembly: SecurityRules(SecurityRuleSet.Level12)]

10. You need to create a partially trusted host for an assembly in your application. What should you do to accomplish this?

+   a. Apply the following attribute to the assembly
+   [assembly: SecurityRules(SecurityRuleSet.Level11)]
+   b. Apply the following attribute to the assembly
+   [assembly: SecurityRules(SecurityRuleSet.Level12)]
+   c. Apply the following attribute to the assembly
+   [assembly: AllowPartiallyTrustedCallers()]
+   d. Use the AppDomain.CreateDomain method

# Competency Assessment

# Project 6-1: Using the RijndaelManaged Class for Secret-Key Encryption

You are developing a program that manipulates text files. You need to encrypt and decrypt your files by using the RijndaelManaged class. How would you write such a program?

# Project 6-2: Getting User Identity and Group Membership

You are developing a program that needs to find out the identity of the logged-in Windows user and the name of the Windows Groups that the user is a member of. How would you write a program to retrieve this information?