D. Incorrect. The DROP USER statement enables you to drop a user. You can't use this statement to enable a disabled login.

# QUESTION 5 Correct Answer: C

+   A. Incorrect. The expiration of Dan Bacon's login is determined by the expiration date of the certificate that is configured on line 08.

+   B. Incorrect. The asymmetric key created in line 10 is not related to the expiration of Dan Bacon's login.

+   C. Correct. Altering line 08 enables you to alter the expiration date of the certificate associated with Dan Bacon's login.

+   D. Incorrect. The login created in line 11 is not related to the expiration of Dan Bacon's login.

# QUESTION 6 Correct Answer: C

+   A. Incorrect. This account authenticates by using an Active Directory user account.

+   B. Incorrect. This account authenticates by using SQL Server authentication.

+   C. Correct. This account authenticates by using an asymmetric key.

+   D. Incorrect. This account authenticates by using a certificate.

# QUESTION 7 Correct Answer: A

+   A. Correct. The contoso\Account_Two login is added to the TableCreator role in line 25.

+   B. Incorrect. The contoso\Group_Two login is not a member of the TableCreator role after the case study code has been executed.

+   C. Incorrect. The sql_user_a login is not a member of the TableCreator role after the case study code has been executed.

+   D. Incorrect. The Dan_Bacon login is not a member of the TableCreator role after the case study code has been executed.

# QUESTION 8 Correct Answer: B

+   A. Incorrect. Login contoso\Account_Two is not disabled by the case study code.

+   B. Correct. Line 12 disables login sql_user_a.

+   C. Incorrect. Login sql_user_e is not disabled by the case study code.

+   D. Incorrect. Login Dan_Bacon is not disabled by the case study code.

# QUESTION 9 Correct Answer: D

+   A. Incorrect. The sp_addrolemember stored procedure enables you to add users to roles. You cannot use this stored procedure to remove a login from a role.

+   B. Incorrect. The DROP ROLE statement enables you to drop a flexible database role. You cannot use this statement to remove a login from a role.