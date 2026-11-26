
Now, because the Silverlight client won't interact with the MembershipProvider directly, you also need an additional method in the UserInformationService that not only acts as a proxy to the ResetPassword method but also makes use of the SendEmail method created earlier to actually send the new password to the user and return true to the caller. If the user failed to answer the security question correctly, this method does not send the e-mail and instead returns false to the caller. The following code shows the ResetPassword proxy method required by the Silverlight client.

```
[Invoke]
public bool ResetPassword(string email, string answer)
{
    string tempPassword = provider.ResetPassword(email, answer);

    if (!String.IsNullOrEmpty(tempPassword))
    {
        SendEmail("FitnessTrackerPlus Important Information",
            String.Format("Here is your new temporary password: {0}", tempPassword),
            email, "admin@fitnesstrackerplus.com");

        return true;
    }

    return false;
}
```

Code snippet UserInformationService.cs

At this point, you have service methods that can retrieve the UserInformation instance based on the supplied e-mail, and you can also reset the password for the user assuming that they have answered the security question correctly. Now all you need to do is implement the code behind logic, which really only involves implementing the Click event of the Submit button. In the following code, the behavior of the Click event varies depending on which StackPanel is currently visible. For example, if the StackPanel that collects the e-mail address is currently visible, the UserInformationService is used to collect the UserInformation object containing the security question for the user. Otherwise, if the StackPanel containing the security question is currently being displayed, the ResetPassword method will be called and, assuming the user supplied the correct answer to the security question, a new temporary password will be sent to the e-mail address that was provided.

```
private void Submit_Click(object sender, RoutedEventArgs e)
{
    UserInformationContext context = new UserInformationContext();

    if (EmailPanel.Visibility == Visibility.Visible)
    {
        if (!String.IsNullOrEmpty(Email.Text))
        {
            context.Load<UserInformation>(context.GetUserQuery(Email.Text),
                (Completed) =>
                {
                    if (!Completed.HasError)
                    {
                        UserInformation user = Completed.Entities.FirstOrDefault();
                        if (user == null)
                            MessageBox.Show("No user was found with the supplied email address");
                        else
                        {
                            SecurityQuestion.Text = user.security_question;
                            SecurityPanel.Visibility = Visibility.Visible;
                            EmailPanel.Visibility = Visibility.Collapsed;
                        }
                    }
                    else
                        MessageBox.Show("No user was found with the supplied email address");
                }, null);
        }
    }
    else if (SecurityPanel.Visibility == Visibility.Visible)
    {
        context.ResetPassword(Email.Text, SecurityAnswer.Text,
            (Completed) =>
            {
                if (!Completed.HasError)
                {
                    if (Completed.Value)
                        MessageBox.Show("A new temporary password has been sent to your email address");
                    else
                        MessageBox.Show("You have provided an incorrect answer to your security question");
                }
            }, null);
    }
}
```

Code snippet ResetPassword.xaml.cs

## Discount ASP.NET

In the “Design” section, the decision was made to deploy FitnessTrackerPlus to a shared hosting provider. The hosting provider is Discount ASP.NET because it provides great support for .NET, Silverlight 4, WCF RIA Services, and so on. In addition to this support, Discount ASP.NET also provides many utilities that make management and deployment of your Silverlight application and SQL Server database a breeze. You can get started by creating and configuring an account over at Discount ASP.NET by following these steps:

- 1. When you create your new account at Discount ASP.NET, you want to be sure to include the basic SQL Server 2008 Add-on Feature to your account so that you can use the FitnessTrackerPlus database.
- 2. Log into the site. You're presented with a dashboard page, which gives you access to your account information, billing management, e-mail accounts, various web server tools and utilities, database management and more. Figure 12-2 shows the control panel page for FitnessTrackerPlus.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_502_0.png)

FIGURE 12-2

- 3. Click the Account Info/Edit link and take note of the FTP Information section. You'll need these details when you are ready to actually deploy the FitnessTrackerPlus application files.
- 4. For FitnessTrackerPlus you'll deploy everything via FTP, so grab a copy of a good FTP Client program such as Filezilla, which is highly recommended.
- 5. After you have the FTP information, it's time to get familiar with a utility that you'll use any-time you want to make changes to the IIS configuration. Click Tools & Utilities ➝ IIS Tools. This loads the page shown in Figure 12-3. As you can see, from here you have access to many important IIS settings.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_503_0.png)

FIGURE 12-3

- 6. Although you are using a shared hosting provider, you still have some configuration options available for your web application. You need to make sure that you enable the FitnessTrackerPlus.aspx page as a default document. When visitors type http://www.fitnesstrackerplus.com in their web browser, you want to make sure that the main page containing the Silverlight application is displayed. Figure 12-4 shows this being added under the Default Documents tab.
- 7. Make sure that directory browsing has been disabled under the Directory Browsing tab shown in Figure 12-5. You don't want visitors to view the entire contents of the application directory because this could compromise the site's security.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_504_0.png)

FIGURE 12-4

![](img/48bd489c833bd759ce4dd6ba5f9656fe_504_1.png)

FIGURE 12-5

- 8. Shut down your website instance before actually uploading any files. Under the Start/Stop Web tab you have the ability to stop and start your website instance whenever you are performing site maintenance. When the instance is stopped, visitors are shown a Web Page Unavailable page. Figure 12-6 shows that the instance of FitnessTrackerPlus has been shut down and is ready for maintenance while Figure 12-7 shows the Site Unavailable page that visitors will see as you work on deploying the site files.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_505_0.png)

FIGURE 12-6

![](img/48bd489c833bd759ce4dd6ba5f9656fe_505_1.png)

FIGURE 12-7

At this point you are ready to build FitnessTrackerPlus and deploy the necessary files to Discount ASP.NET. To do so, follow these steps:

- 1. Make sure that you are building a Release version of the application, so in Visual Studio look for the active configuration in the toolbar and change it from Debug to Release.
- 2. Right-click the ASP.NET project and select Rebuild.
- 3. Once the build is complete, fire up your FTP client and log in to the appropriate Discount ASP.NET FTP Server using the credentials you were provided on the Account Info page. You may find that some folders have already been created in your root.
- 4. For FitnessTrackerPlus, these folders aren't needed so they can be safely deleted.
- 5. Upload the FitnessTrackerPlus files.
- 6. Navigate to the Release folder that was generated under the ASP.NET Project folder. From this folder, you need to upload all the files/folders in the directory with the exception of the obj directory, if there is one.
- 7. Once the FTP transfer is completed, you can go back to the Discount ASP.NET Control Panel page and turn the IIS site instance back on. If everything was completed correctly, navigating to the site should bring up the main FitnessTrackerPlus.aspx page.

There is one more crucial step that needs to be followed before declaring FitnessTrackerPlus available to the world and that is to set up the SQL Server database.

Currently, the database resides in a file called FitnessTrackerPlus.mdf. This file was uploaded to the App_Data directory. Now the current connection string is set up in a way that allows your local instance of SQL Server Express 2008 to attach the file and run. This won't work for your deployed solution. Instead of attaching the MDF file in the connection string, you will need to make use of the SQL Server instance that has been provided to you as part of your Discount ASP.NET account. Follow these steps:

- 1. You can find your SQL Server account information along with several other great database tools under the Database Management link on the Control Panel page. Because you added the SQL Server 2008 Add-On to your account, you can find the database connection information by then clicking the MS SQL 2008 link. After the page is loaded, you will be presented with a few tabs; the main display should show you the SQL Server Name, Database Name, Database Space, Database Login, SQL Usage Meter, and even the appropriate Connection String to use in the web.config file.
- 2. Copy this connection string and replace the following connection string line in the web.config file with the one from your Discount ASP.NET account:

```xml
<connectionStrings>
    <add name="FitnessTrackerPlusConnectionString"
         connectionString="Data Source=.\SQLEXPRESS;AttachDbFilename=|DataDirectory|\FitnessTrackerPlus.mdf;Integrated Security=True;User Instance=True"
         ProviderName="System.Data.SqlClient" />
</connectionStrings>
```

![](img/48bd489c833bd759ce4dd6ba5f9656fe_506_0.png)
