```
13 USE [master]
14 GO
15 ALTER DATABASE [model] SET RECOVERY FULL WITH NO_WAIT
16 GO
17 GO
18 sp_configure 'Database Mail XPs', 1;
19 GO
20 RECONFIGURE;
21 GO
22 EXECUTE msdb.dbo.sysmail_add_account_sp
23 @account_name = 'Litware2012 Administrator',
24 @email_address = 'litware2012@contoso.com',
25 @mailserver_name = 'smtp.contoso.com' ;
26 EXECUTE msdb.dbo.sysmail_add_profile_sp
27 @profile_name = 'Litware2012 Mail Profile',
28 @description = 'Profile used for administrative mail.' ;
29 EXECUTE msdb.dbo.sysmail_add_profileaccount_sp
30 @profile_name = 'Litware2012 Mail Profile',
31 @account_name = 'Litware2012 Administrator',
32 @sequence_number = 1;
33 EXECUTE msdb.dbo.sysmail_add_principalprofile_sp
34 @profile_name = 'Litware2012 Mail Profile',
35 @principal_id = 0,
36 @is_default = 1;
37 EXECUTE msdb.dbo.sp_set_sqlagent_properties @email_save_in_sent_folder=1,
38 @databasemail_profile='Litware2012 Mail Profile',
39 @use_databaseemail=1;
```

# Questions

Answer the following questions to test your knowledge of the information in this case study. Refer to the code sample as necessary. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

# QUESTION 1

Which line of code would you change if you wanted to increase the maximum amount of memory available to the instance?

+   A. 09
+   B. 05
+   C. 07
+   D. 17

# QUESTION 2

Which of the following steps must you perform before executing lines 36 through 38 of the case study code?

+   A. Start the SQL Server Browser service.
+   B. Stop the SQL Server Agent service.