
## A web.config file that uses custom role and membership providers

```
<configuration>
<connectionStrings>
<add name="LocalDbProviderConnectionString"
connectionString="Data Source=(LocalDB)\v11.0;AttachDbFilename=
|DataDirectory|\ASPNETDB.mdf;Integrated Security=True"
providerName="System.Data.SqlClient" />
</connectionStrings>
<system.web>
...
<roleManager defaultProvider="AspNetSqlLocalDbProvider">
<providers>
<clear />
<add name="AspNetSqlLocalDbProvider"
connectionStringName="LocalDbProviderConnectionString"
type="System.Web.Security.SqlRoleProvider" />
</providers>
</roleManager>
<membership defaultProvider="AspNetSqlLocalDbProvider">
<providers>
<clear />
<add name="AspNetSqlLocalDbProvider"
connectionStringName="LocalDbProviderConnectionString"
type="System.Web.Security.SqlMembershipProvider" />
</providers>
</membership>
</system.web>
</configuration>
```

## Description

- If you're using SQL Server Express, you can use the Web Site Administration Tool out of the box with no configuration needed. This tool uses the ASPNETDB.mdf database file in the App_Data folder.
- If you're using SQL Server Express LocalDB, you need to modify the web.config file as shown above before you can use the Web Site Administration Tool. First, you must provide the connection string for the default data provider. Second, you must provide settings for the default role and membership providers, which use the connection string for the default data provider.
- Whether you're using SQL Server Express or the LocalDB version of SQL Server Express, you don't need to create the ASPNETDB.mdf database file. It will be created automatically when you start using the Web Site Administration Tool.
- If you want to create custom role and membership providers, you can do that. For more information, please refer to the MSDN documentation.

## Note

- The connection string in the connectionStrings element above is shown on two lines due to space considerations. In your web.config file, it should be on one line.

## How to start the Web Site Administration Tool

To start the ASP.NET Web Site Administration Tool, you use the WEBSITE->ASP.NET Configuration command. This starts a web browser that displays the home page for this tool. Then, you can click on the Security tab to access a web page like the one in figure 19-4. This page lets you set up users, create groups of users known as roles, and create access rules that control access to parts of your application.

To set up authentication for the first time, you can click on the link that starts the Security Setup Wizard. This wizard walks you through several steps that allow you to set up the security for your application. Alternatively, you can use the links at the bottom of the page to select the authentication type and manage the users, roles, and access rules for your application.

## How to enable forms-based authentication

By default, a web site is set up to use Windows authentication. If all users will be accessing your web site through a private local Windows network (an intranet), this option may be the easiest to implement because it uses built-in Windows dialog boxes to allow users to log in.

However, if any of your users will access your web site from the Internet, you’ll need to switch to forms-based authentication. To do that, you can click on the Select Authentication Type link from the Security tab of the Web Site Administration Tool to display the page in figure 19-4. Then, you can select the From the Internet option. When you use this option, you’ll need to create a web form that allows users to log in as shown later in this chapter.

## The Security tab of the Web Site Administration Tool

![](img/5851b0288f4f8850a77a096ee3768af3_642_0.png)

## How to enable forms-based authentication

![](img/5851b0288f4f8850a77a096ee3768af3_642_1.png)

## Description

- To start the ASP.NET Web Site Administration Tool, use the WEBSITE->ASP.NET Configuration command.
- To switch to forms-based authentication, select the From the Internet option. Then, Create User and Manage Users links become available on the main security page.

## How to create and manage roles

Roles allow you to apply the same access rules to a group of users. Although roles are optional and are disabled by default, they make it easy to manage authentication. As a result, you'll typically want to enable roles. Also, since you use roles when you create users and access rules, it's often helpful to set up the roles before you create the users and access rules. That way, you don't have to go back later and edit your users and access rules so they are associated with the correct roles.

To understand how roles work, let's say you create a role named admin for all employees that will be administrators for the web site, and you assign this role to multiple users. Later, if you want to give all users in the admin role additional permissions, you don't have to give the permissions to each user. Instead, you can just give the additional permissions to the admin role and all users in that role will get the new permissions.

Before you can work with roles using the Web Site Administration Tool, you must enable them. To do that, you click on the Enable Roles link in the Security tab. Then, you can click on the Create or Manage Roles link to display a page like the one in figure 19-5.

The first two controls on this page allow you to add roles. To do that, you just enter a name for the role and click on the Add Role button, and the role will appear in the table at the bottom of the page. Then, you can click on the Manage link for the role to add users to the role or to remove users from the role. Or, you can click the Delete link for the role to delete the role entirely.

## User names and roles

| User name | Roles |
|---|---|
| anne | admin |
| mary | admin, custserv |
| mike | custserv |

## How to create and manage roles

![](img/5851b0288f4f8850a77a096ee3768af3_644_0.png)

## Description

- A role allows you to apply the same access rules to a group of users.
- Each user may be associated with one or more roles.
- By default, roles are disabled. To enable them, you need to click on the Enable Roles link in the Security tab.
- Once you enable roles, you can click on the Create or Manage Roles link in the Security tab to display the page shown above. This page lets you add roles, manage all users associated with a role, and delete roles.

## How to create and manage users

The first page displayed in figure 19-6 shows how to use the Web Site Administration Tool to create users. To do that, you start by entering all of the required information for a user. This information includes a user name, a password, an email address, and a security question and answer. The default password policy for an ASP.NET 4.5 application requires that you enter at least seven characters with one of them being a non-alphanumeric character.

If you want to associate the user with one or more roles, you can select the check box next to each role that you want to apply to the user. In this figure, for example, the user is associated with the admin role. When you're done, you can click on the Create User button to create the user.

Once you've created one or more users, you can use the second screen displayed in this figure to manage them. To edit a user's email address, enter or change the description for a user, change the roles assigned to a user, or change a user's status, you can click the Edit User link. You can also change the roles assigned to a user by clicking on the Edit Roles link for the user and then working with the check boxes that are displayed in the Roles column of the table. And you can change a user's status by clearing the Active check box to the left of the user name. This prevents the user from logging into your application but retains his or her information in your database.

If your application contains many users, you may need to use the Search For Users controls to search for users. When you use these controls, you can search by user name or email address. For example, to search by email address, you can select the E-mail option from the Search By drop-down list, enter the email address in the For text box, and click on the Find User button. If necessary, you can use the asterisk (*) wildcard for multiple characters, and you can use the question mark (?) wildcard for a single character. Alternatively, you can click on the letters displayed on this page to display all users whose user name or email address begins with the specified letter. Either way, you should be able to quickly find the user that you're looking for.
