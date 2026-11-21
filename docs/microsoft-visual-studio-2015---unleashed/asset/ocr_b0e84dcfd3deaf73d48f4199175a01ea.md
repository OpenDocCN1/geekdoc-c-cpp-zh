![](bbox=[0.123, 0.068, 0.882, 0.412])

FIGURE 12.10 The Azure hosted website inside Visual Studio.

# # Deploy/Publish an Application to Azure

You can use Visual Studio to build, run, and debug your application locally (using your localhost server) as you would any application. Visual Studio also simplifies publishing to Azure when you are ready to post the build to a server (typically for testing, but it can also be used for production).

To get started, you can use the Publish link inside the Web Publish Activity View, Other Windows, Web Publish Activity), as shown at the bottom of Figure 12.10. This dialog makes executing a publishing activity quick (using the toolbar) and allows you to see the activity results as they happen. However, the first time you set up your publishing profile, you will want to use the Publish Web Wizard. You typically access this by right-clicking the web application inside Solution Explorer and choosing Publish.

Figure 12.11 shows the Profile screen inside the Publish Web Wizard. From here you can select which publishing profile you want to configure (using Manage Profiles). Having multiple publishing profiles allows you to deploy the same application to different environments with different settings. Notice, too, that you can select the publish target as an Azure web app or VM. Doing so downloads the configuration from Azure for the given environment.