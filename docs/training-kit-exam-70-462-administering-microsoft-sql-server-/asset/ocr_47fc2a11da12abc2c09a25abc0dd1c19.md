# # Case Scenario 2: Deploying Transparent Data Encryption

You want to deploy Transparent Data Encryption (TDE) to protect the ContosoCars2012 database hosted on one of your organization's SQL Server 2012 Database Engine instances. With that in mind, answer the following questions:

+   1. Which query would you use to create a master encryption key with the password P@ssw0rd?
+   2. Which query would you use to create the certificate that encrypts the database if the certificate name is ServerCertA and the subject name is Server Certificate A?
+   3. Which query would you use to create a Database Encryption Key (DEK) for the ContosoCars2012 database if you were using the AES_128 encryption algorithm and ServerCertA?
+   4. Which query would you use to encrypt the ContosoCars2012 database?
+   5. Which query would you use to back up the server certificate to a file named CertExport and the private key to a file named PrivateKey with the password P@ssw0rd?

# ## Suggested Practices

To help you successfully master the exam objectives presented in this chapter, complete the following tasks.

# ## FILESTREAM and FileTable

Prior to completing each task in the following practices, list the steps you would take to accomplish the task. After completing the task, assess how accurately you predicted the necessary steps.

+   ■ Practice 1 Enable FILESTREAM on the ALTERNATE instance hosted on server SQL-A.
+   ■ Practice 2 Create a new custom database on the ALTERNATE instance on server SQL-A. Create and populate a FileTable in this database.

# ## Transparent Data Encryption and Table Partitioning

Prior to completing each task in the following practices, list the steps you would take to accomplish the task. After completing the task, assess how accurately you predicted the necessary steps.

+   ■ Practice 1 Encrypt the new database on the ALTERNATE instance of SQL-A by using TDE.
+   ■ Practice 2 Add a second filegroup and files to the new custom database. Create a partitioned table that uses the primary and second filegroup.