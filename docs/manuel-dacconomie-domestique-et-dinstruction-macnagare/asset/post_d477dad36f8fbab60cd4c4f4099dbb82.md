

- C. Correct. You modify line 24 to alter the address of the SMTP mail server used by the Litware2012 Administrator database mail account.

- D. Incorrect. You modify line 37 to alter which database mail profile is used by SQL Server Agent.

## QUESTION 4 Correct Answer: B

- A. Incorrect. This statement configures index fill factor.

- B. Correct. This statement configures minimum instance memory.

- C. Incorrect. This statement configures maximum instance memory.

- D. Incorrect. This statement enables database mail.

## QUESTION 5 Correct Answer: C

- A. Incorrect. Use the backup compression default parameter to enable or disable default backup compression on an instance.

- B. Incorrect. Setting the affinity I/O mask option enables you to configure which processor cores are used by the Database Engine instance for input/output operations.

- C. Correct. Setting the affinity mask enables you to configure which processor cores are used by the Database Engine instance for processing tasks.

- D. Incorrect. Setting the recovery interval parameter with the sp_configure stored procedure enables you to specify a maximum value of time between the creation of automatic checkpoints.

## QUESTION 6 Correct Answer: A

- A. Correct. You would change line 15 to alter the default recovery model of the model database, which is used as the template database for all newly created databases.

- B. Incorrect. Line 17 enables database mail; it does not configure the default recovery model.

- C. Incorrect. Line 09 configures the default index fill factor; it does not configure the default recovery model.

- D. Incorrect. Line 38 configures SQL Server Agent to use database mail for sending notifications; it does not configure the default recovery model.

## QUESTION 7 Correct Answer: A

- A. Correct. You modify line 34 to configure the principal profile as either public or private.

- B. Incorrect. You modify line 23 to alter the email address of the Litware2012 Administrator database mail account.

- C. Incorrect. You modify line 24 to alter the address of the SMTP mail server used by the Litware2012 Administrator database mail account.

- D. Incorrect. You modify line 37 to alter which database mail profile is used by SQL Server Agent.

## QUESTION 8 Correct Answer: A

- A. Correct. This statement configures the default index fill factor.

- B. Incorrect. This statement configures the minimum instance memory.

- C. Incorrect. This statement configures maximum instance memory.

- D. Incorrect. This statement enables database mail.

## QUESTION 9 Correct Answer: D

- A. Incorrect. The backup compression default parameter enables you to enable or disable default backup compression on an instance.

- B. Incorrect. Setting the affinity I/O mask option enables you to configure which processor cores are used by the Database Engine instance for input/output operations.

- C. Incorrect. Setting the affinity mask enables you to configure which processor cores are used by the Database Engine instance for processing tasks.

- D. Correct. Setting the recovery interval parameter by using the sp_configure stored procedure enables you to specify a maximum value of time between the creation of automatic checkpoints.

## QUESTION 10 Correct Answer: B

- A. Incorrect. The master database stores all system-level information for the instance.

- B. Correct. The model database serves as the template database for all new databases.

- C. Incorrect. SQL Server Agent uses the msdb system database for scheduling jobs and alerts.

- D. Incorrect. The tempdb system database stores temporary objects; it is regenerated when the Database Engine restarts.

## QUESTION 11 Correct Answer: D

- A. Incorrect. This statement configures the default index fill factor.

- B. Incorrect. This statement configures the minimum amount of memory available to the instance.

- C. Incorrect. This statement configures the maximum amount of memory available to the instance.

- D. Correct. The EXEC sys.sp_configure 'Database Mail XPs', 1; statement enables database mail, although lines 21 through 35 configure database mail with accounts and provide principal profiles.

## QUESTION 12 Correct Answer: B

- A. Incorrect. You modify line 34 to configure the principal profile as either public or private.

- B. Correct. You modify line 23 to alter the email address of the Litware2012 Administrator database mail account.

- C. Incorrect. You modify line 24 to alter the address of the SMTP mail server used by the Litware2012 Administrator database mail account.

- D. Incorrect. You modify line 37 to alter which database mail profile is used by SQL Server Agent.

## QUESTION 13 Correct Answer: A

- A. Correct. You use the backup compression default parameter to enable or disable default backup compression on an instance.

- B. Incorrect. Setting the affinity I/O mask option enables you to configure which processor cores are used by the Database Engine instance for input/output operations.

- C. Incorrect. Setting the affinity mask enables you to configure which processor cores are used by the Database Engine instance for processing tasks.

- D. Incorrect. Setting the recovery interval parameter by using the sp_configure stored procedure enables you to specify a maximum value of time between the creation of automatic checkpoints.

## QUESTION 14 Correct Answer: B

- A. Incorrect. The master database stores all system-level information for the instance.

- B. Correct. This system database is used by SQL Server Agent for scheduling jobs and alerts.

- C. Incorrect. This system database stores temporary objects and is regenerated when the Database Engine restarts.

- D. Incorrect. This system database serves as the template database for all new databases.

## QUESTION 15 Correct Answer: C

- A. Incorrect. The ALLOW_SNAPSHOT_ISOLATION option determines whether statements see a snapshot of data as it exists at the start of the transaction.

- B. Incorrect. The ENCRYPTION option determines whether new databases are created with transparent data encryption enabled.

- C. Correct. The AUTO_SHRINK option determines whether new databases are created with the automatic shrink option on. You would disable this option to accomplish your goal.

- D. Incorrect. The AUTO_CLOSE option determines whether the database is shut down cleanly when the last user exits.

## QUESTION 16 Correct Answer: A

- A. Correct. This system database stores all system-level information for the instance, including login information.

- B. Incorrect. This system database serves as the template for all new databases.

- C. Incorrect. This system database is used by SQL Server Agent for scheduling jobs and alerts.

- D. Incorrect. This system database stores temporary objects.

## QUESTION 17 Correct Answer: D

- A. Incorrect. You modify line 34 to configure the principal profile as either public or private.

- B. Incorrect. You modify line 23 to alter the email address of the Litware2012 Administrator database mail account.

- C. Incorrect. You modify line 24 to alter the address of the SMTP mail server used by the Litware2012 Administrator database mail account.

- D. Correct. You modify line 37 to alter which database mail profile is used by SQL Server Agent.

## QUESTION 18 Correct Answer: B

- A. Incorrect. You use the backup compression default parameter to enable or disable default backup compression on an instance.

- B. Correct. Setting the affinity I/O mask option enables you to configure which processor cores are used by the Database Engine instance for input/output operations.

- C. Incorrect. Setting the affinity mask enables you to configure which processor cores are used by the Database Engine instance for processing tasks.

- D. Incorrect. Setting the recovery interval parameter by using the sp_configure stored procedure enables you to specify a maximum value of time between the creation of automatic checkpoints.

## QUESTION 19 Correct Answer: D

- A. Incorrect. You configure the model and not the tempdb database when you want to have all new databases on the instance use transparent data encryption.

- B. Incorrect. You configure the model and not the master database when you want to have all new databases on the instance use transparent data encryption.

- C. Incorrect. You configure the model and not the msdb database when you want to have all new databases on the instance use transparent data encryption.

- D. Correct. You configure the model database with the SET ENCRYPTION ON option to have all new databases on the instance use transparent data encryption.

