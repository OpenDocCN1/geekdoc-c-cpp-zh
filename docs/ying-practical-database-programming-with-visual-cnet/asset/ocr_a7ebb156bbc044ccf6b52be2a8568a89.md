![](bbox=[0.192, 0.102, 0.683, 0.402])

Figure 2.41 Opened Login page.

You can login as an Administrator by entering SYSTEM into the Username box and password you selected during your download and installation of the Oracle Database 10g XE into the Password box if you want to use the whole system. But if you want to create customer databases, you must create a new user and login as that user. We will concentrate on creating a customer database, CSE_DEPT, in this source only. If you want to work as an Administrator to create and manage all data sources, just log on yourself as an Administrator. There is no difference between the Administrator and a specific database user in creating and manipulating tables in Oracle Database 10g XE, and the only difference is that the Administrator has more control abilities than any specific database user.

In Oracle Database 10g XE, only a single database instance is allowed to be created and implemented for any database applications. To make the database simple and easy, each database object is considered as a schema, and each schema is related to a user or a user account. When you create a new user and assign a new account to that user, you create a new schema. A schema is a logical container for the database objects (such as tables, views, triggers, etc.) that the user creates. The schema name is the same as the username and can be used to unambiguously refer to objects owned by the user.

After you download and installed Oracle Database 10g XE, by default that database contains a lot of default utility tables, and most of them are not related to our special applications. In order to specify a database for our applications, we need to create a user database or a schema to meet our specific requirements in our applications. Following we will use the CSE_DEPT database as an example to illustrate how to create a user database in Oracle Database 10g XE.

# 2.11.1 Create Oracle User Database

To create a schema or a new user database, we need to create a new user account with the following steps: