
![](img/505bcd46a30c0c14db2ecd47c17ee6c5_502_0.png)

FIGURE 12.7 Use the New ASP.NET Project dialog to link your new project to an Azure website or VM.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_502_1.png)

FIGURE 12.8 Configure your Azure URL, default hosting region, and database as part of the new project creation process.

Figure 12.8 shows the final step in setting up your Visual Studio project to be hosted by Azure. Here you can configure the basic Azure web app hosting settings. You start by creating a site name which also becomes your temporary URL as [SiteName].azurewebsites.net (until you update your DNS to point to an actual URL). You then set an Azure region for hosting the application (typically you select one closest to your users). Finally, you can choose to set up a database to be associated with the site.

The drop-down under Microsoft Azure hosting in Figure 12.6 (set to Website in the figure) includes the alternate choice: Virtual Machine. This allows you to set up your Visual Studio project to be deployed to a VM server that you manage (versus the Azure hosting platform built on PaaS). Figure 12.9 shows the VM setup dialog you receive after selecting this choice. This includes settings for your DNS, the VM location, a username and password, and server sizing. You have a couple dozen choices for VM size based on CPU cores and RAM. (Of course, different pricing applies as you select bigger VMs.)

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_503_0.png)

FIGURE 12.9 You can use Visual Studio to link your website to an Azure VM (versus an Azure web app hosted on PaaS).

Clicking the OK button on either Figure 12.8 or 12.9 will create your new project and related Azure hosting infrastructure. (Provision a VM or create an Azure web app.) Visual Studio will also link your project to the given Azure environment to allow for easy deployment (also called publishing by Visual Studio). It can take a few minutes for your provisioning to complete (especially for VMs); however, Visual Studio will notify you when it’s complete in both the Output and the Web Publish Activity windows.

Figure 12.10 shows a completed project setup for Azure web apps. (The VM solution looks similar in the end.) Notice the link from Server Explorer to the site. (We cover this in upcoming sections.) Also, notice that the solution inside Solution Explorer now contains a folder called PublishScripts. These are the scripts Visual Studio uses to publish your site to Azure. You can add similar scripts to an existing site to connect it to Azure in the same way (more on this to follow).

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_504_0.png)

FIGURE 12.10 The Azure hosted website inside Visual Studio.

## Deploy/Publish an Application to Azure

You can use Visual Studio to build, run, and debug your application locally (using your localhost server) as you would any application. Visual Studio also simplifies publishing to Azure when you are ready to post the build to a server (typically for testing, but it can also be used for production).

To get started, you can use the Publish link inside the Web Publish Activity View (Other Windows, Web Publish Activity), as shown at the bottom of Figure 12.10. This dialog makes executing a publishing activity quick (using the toolbar) and allows you to see the activity results as they happen. However, the first time you set up your publishing profile, you will want to use the Publish Web Wizard. You typically access this by right-clicking the web application inside Solution Explorer and choosing Publish.

Figure 12.11 shows the Profile screen inside the Publish Web Wizard. From here you can select which publishing profile you want to configure (using Manage Profiles). Having multiple publishing profiles allows you to deploy the same application to different environments with different settings. Notice, too, that you can select the publish target as an Azure web app or VM. Doing so downloads the configuration from Azure for the given environment.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_505_0.png)

FIGURE 12.11 Use the Publish Web Wizard to manage publish profiles (target environments and configuration) for your application.

The next step is to set the Connection information for your selected publishing profile. Most of this information should be configured already by Visual Studio on your behalf. Figure 12.12 shows the Connection information for publishing a website to Azure. The first option, Publish Method, allows you to set the publish method as a web deployment (via HTTP), create a web deployment package (to be deployed by a deployment service), use FTP, or use the file system for deployment. In this case, we have selected Web Deploy.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_506_0.png)

FIGURE 12.12 The Connection tab allows you to choose your deployment method, URL, and other server connection settings.

You will also want to click the Validate Connection button, as shown in Figure 12.12. This ensures your Web Deploy can connect to the environment for deployment.

The next step in the wizard is to configure the deployment settings. Figure 12.13 shows an example. The Configuration drop-down allows you to select a Debug or Release build for the application deployment. This makes sure the appropriate Web.config version is published with your web application. (Typically the Debug version points to debug data/server settings and the Release version points to production.) The File Publish Options allow you to set whether files should be removed from the destination, precompiled during publishing (to eliminate “warm-up” for first-time access), or exclude any test data you might have in the App_Data folder. Finally, if you have a database associated to the application, you would set that information here, too.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_507_0.png)

FIGURE 12.13 The Settings tab is used to set a Debug or Release version of the deployment.

The last step in the Publish Web Wizard is shown in Figure 12.14. Here you can create a preview of your deployment. Clicking Start Preview runs the publish profile and determines actions to be taken by file. Figure 12.15 shows the results by file.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_508_0.png)

FIGURE 12.14 The Preview tab allows you to kick off a preview of actions to be taken by file as part of the publish process.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_508_1.png)

FIGURE 12.15 You can preview each file to be added, updated, or removed as part of the publishing process.

The last step is to click the Publish button. This kicks off the publish activity and shows the results inside both the Output and the Web Publish Activity windows. Once the publish activity has succeeded, Visual Studio will launch your site in a browser for verification. Figure 12.16 shows the site running inside a browser. (Notice the temporary URL.)

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_509_0.png)

FIGURE 12.16 The Azure web app running in Azure post-publish.

## Note

Subsequent deployments do not need to go through the wizard. Once they're configured, you can kick off another deployment from the Web Publish Activity window using the toolbar at the top of the window. (Refer to Figure 12.10, where the toolbar is grayed out because the profile configuration has yet to be set up.) Here you select a publish profile and click the Publish Web icon next to the selected profile. This will redeploy your site using the same configuration you set up previously.

## Set Up an Existing Application to Publish to an Azure web app

You can set up an existing application with a publishing profile. You do not have to link your project to Azure at the time of creation (as shown in Figure 12.7). For example, suppose you have an existing application, as shown in the Solution Explorer inside Figure 12.17. Notice there is no publishing profile associated with the solution (as compared to Figure 12.10).
