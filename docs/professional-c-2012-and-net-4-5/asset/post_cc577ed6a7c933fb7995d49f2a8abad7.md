
![](img/9fdff676649c44eb6299d9627f96c2c3_537_0.png)

FIGURE 18-6

Next, you will see the dialog as shown in Figure 18-7, which also appears on Windows 7 and older systems. It's the same issue with the certificate, the publisher is unknown. Clicking on the More Information link, the user can get more information about the certificate, and see that the application wants full-trust access. If the user trusts the application, he or she can click the Install button to install the application.

![](img/9fdff676649c44eb6299d9627f96c2c3_537_1.png)

After the installation, you can find the application with the Start menu, and it's also listed with Programs and Features in the control panel.

FIGURE 18-7

## ClickOnce Deployment API

With the ClickOnce settings you can configure the application to automatically check for updates as discussed earlier, but often. Often this is not a practical approach. Maybe some super-users should get a new version of the application earlier. If they are happy with the new version, other users should be privileged to receive the update as well. With such a scenario, you can use your own user-management information database, and update the application programmatically.

For programmatic updates, the assembly System.Deployment and classes from the System.Deployment namespaces can be used to check application version information and do an update. The following code snippet (code file MainWindow.xaml.cs) contains a click handler for an Update button in the application. It first checks whether the application is a ClickOnce-deployed application by checking the IsNetworkDeployed property from the ApplicationDeployment class. Using the CheckForUpdateAsync method, it determines whether a newer version is available on the server (in the update directory specified by the ClickOnce settings). On receiving the information about the update, the CheckForUpdateCompleted event is fired. With this event handler, the second argument (type CheckForUpdateCompletedEventArgs) contains information on the update, the version number, and whether it is a mandatory update. If an update is available, it is installed automatically by calling the UpdateAsync method:

```
private void OnUpdate(object sender, RoutedEventArgs e)
{
    if (ApplicationDeployment.IsNetworkDeployed)
    {
        ApplicationDeployment.CurrentDeployment.CheckForUpdateCompleted +=
            (sender1, e1) =>
            {
                if (e1.UpdateAvailable)
                {
                    ApplicationDeployment.CurrentDeployment.UpdateCompleted +=
                        (sender2, e2) =>
                        {
                            MessageBox.Show("Update completed");
                        };
                    ApplicationDeployment.CurrentDeployment.UpdateAsync();
                }
                else
                {
                    MessageBox.Show("No update available");
                }
            };
        ApplicationDeployment.CurrentDeployment.CheckForUpdateAsync();
    }
}
```

Using the Deployment API code, you can manually test for updates directly from the application.

## WEB DEPLOYMENT

With web applications, binaries for controllers (MVC) or code-behind (Web Forms), as well as HTML, JavaScript files, style sheets, and configuration files need to be deployed.

The easiest way to deploy a web application is to use Web Deploy. This feature is available both with on-premises IIS as well as Windows Azure websites. With Web Deploy, a package is created that can be directly uploaded with IIS. This package is a zip file that contains all the content needed for a web application, including database files.

### Web Application

To demonstrate Web Deploy, a new ASP.NET MVC 4 project using the template Internet Application is created. This automatically creates an application with Home and About pages, including login and registration, as shown in Figure 18-8.

![](img/9fdff676649c44eb6299d9627f96c2c3_538_0.png)

FIGURE 18-8

### Configuration Files

One important part of the web application is the configuration file. In terms of deployment, you have to consider different versions of this file. For example, if you are using a different database for the web application that is running on the local system, there's a special testing database for the staging server, and of course a live database for the production server. The connection string is different for these servers, just as the debug configuration differs.

If you create separate Web.config files for these scenarios and then add a new configuration value to the local Web.config file, it would be easy to overlook changing the other configuration files.

Visual Studio offers a special feature to deal with that. You can create one configuration file, and define how the file should be transformed to the staging and deployment servers. By default, with an ASP.NET web project, in the Solution Explorer you can see a Web.config file alongside Web.debug.config and Web.release.config. These two later files contain only transformations. You can also add other configuration files, e.g., for a staging server, as well. This can be done by selecting the solution in Solution Explorer, opening the Configuration Manager, and adding a new configuration (e.g., a Staging configuration). As soon as a new configuration is available, you can select the Web.config file, and choose the Add Config Transform option from the context menu. This then adds a config transformation file with the name of the configuration, e.g., Web.Staging.config.

The content of the transformation configuration file just defines transformations from the original configuration file, e.g., the compilation element below system.web is changed to remove the debug attribute as follows:

```
<system.web>
  <compilation xdt:Transform="RemoveAttributes(debug)" />
```

### Creating a Web Deploy Package

To define the deployment for a web application, the project properties provide the Package/Publish Web settings (see Figure 18-9). With the configuration, you can select to publish only the files needed to run the application. This excludes all the C# source code files. Other options are to publish all files in the project, or all files in the project folder.

With the items to deploy, you can specify including databases with the package that are defined with the separate Package/Publish SQL tab. There you can import databases from the configuration file, and create SQL scripts to create the schema and also load data. These scripts can be included with the package to create a database on the target system.

The other configuration options with Package/Publish Web are the name of the zip file and the name of the IIS application. When deploying the package to IIS, the name defined with the package is the default unless the administrator deploying the web application overrides it with a different name.

![](img/9fdff676649c44eb6299d9627f96c2c3_539_0.png)

FIGURE 18-9

After the package is configured, the Publish menu in the context menu of the Solution Explorer can be selected to create a package. The first dialog enables creating or selecting a profile. Profiles can be used to deploy packages to different servers, e.g., you can define one profile to deploy to the staging server, and one profile for the production server. If you are running your site on Windows Azure websites, you can download a profile from Windows Azure that can be imported with the Publish Web tool. This profile contains a URL for the server as well as a username and password. The second dialog of this wizard enables to specify the publish method. Valid options are to create a Web Deploy Package (which you do now), directly perform a Web Deploy to a server, or use FTP, the file system, or the FrontPage Server Extensions. Figure 18-10 shows the Publish Web dialog selected, and here after defining the package location and the name of the website. The Web Deploy dialog enables you to specify the configuration that should be deployed to the package. If you created the Staging configuration earlier, now Debug, Release, and Staging configurations are available.

![](img/9fdff676649c44eb6299d9627f96c2c3_540_0.png)

FIGURE 18-10

After completing the wizard and clicking the Publish button, the Web Deploy package is created. You can open it to see the files in the package. If you have IIS running, you can open the IIS Manager to deploy the zip file and create a new web application.

## WINDOWS 8 APPS

Installing Windows 8 apps is a completely different story. With normal .NET applications, copying the executable with the DLLs as shown earlier with xcopy deployment is one way to go. This is not an option with Windows 8 apps. Unpackaged apps can only be used on systems with a developer license. Windows 8 apps need to be packaged. This enables the app in the Windows Store to make the application broadly available in the Windows Store. There's also a different option to deploy Windows 8 apps in an environment without adding it to the Windows Store. This is known as sideloading. With all these options it is necessary to create an app package, so let's start with that.
