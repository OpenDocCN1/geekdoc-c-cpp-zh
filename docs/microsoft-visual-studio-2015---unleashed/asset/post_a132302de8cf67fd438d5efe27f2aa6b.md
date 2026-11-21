
![](img/505bcd46a30c0c14db2ecd47c17ee6c5_496_0.png)

### FIGURE 12.1 Sign up for Azure using your MSDN, work, or school account to access related benefits.

Once signed up, you have the option to go to get started with a few video tutorials or go directly to the management portal. When you hit the management portal for the first time, the Azure site will walk you through the basics. More on the management portal later in this chapter.

You can also access a usage billing summary page for your account directly from the management portal. Figure 12.2 shows the billing summary information for a newly created, free trial account. From here you can see your usage and upgrade your account if necessary. You can also change subscription details, cancel your subscription, modify your payment method, and more. Notice the Portal link in the upper-right corner. This links you back to the Azure management portal for configuring your services.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_497_0.png)

### FIGURE 12.2 The Azure account summary screen allows basic account management tasks and provides billing information.

## Link Your Account to Visual Studio

Visual Studio 2015 gives you the option to log in (upper-right corner of the IDE). Provided you log in (which is optional) and your ID is associated with an Azure account, you will get access to your Azure environment directly within Visual Studio. You can also add additional Azure accounts to your Visual Studio profile. This enables you to log in to Visual Studio with one account and log in to Azure with a different account. You can also leverage multiple Azure accounts from the same instance of Visual Studio. Let’s take a look at how this works.

You navigate your Azure services from the Server Explorer window (View, Server Explorer). Figure 12.3 shows an example. Notice that the window exposes Azure cloud services, mobile services, notification hubs, SQL databases, web apps, and more. The first time you access Azure this way, you may be prompted to log in to an account that works with Azure.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_498_0.png)

### FIGURE 12.3 Server Explorer allows you to navigate and work with the Azure services for your account(s).

## Manage Azure Subscriptions

The Azure node in Server Explorer provides access to manage your subscriptions through its context menu by right-clicking and selecting Manage and Filter Subscriptions. Figure 12.4 shows the Manage Microsoft Azure Subscriptions dialog. You can see here that there are three accounts already associated to Visual Studio. You can add additional accounts using the link in the bottom right: Add an account. This process simply requires you to log in to your additional account. (See the prior section on setting up that account inside the Azure web app.)

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_498_1.png)

### FIGURE 12.4 Visual Studio allows you to manage your Azure subscriptions from within Server Explorer.

Notice that three of the accounts in Figure 12.4 already have Azure subscriptions and one does not. You can use the link Sign Up for a subscription to add subscriptions to your account. An Azure subscription is a usage plan associated with your account. Figure 12.5 shows the current, available options. You can also access this directly from the portal when adding a subscription to your account. In addition to these options, there is the free trial and the standard benefits you get with MSDN (or a similar account/agreement). Subscriptions control how you will likely pay for the Azure services you use and what support agreement you have with Microsoft.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_499_0.png)

### FIGURE 12.5 You add additional subscriptions to your Azure account from the Azure web app.

> **Note**
> 
> You manage your Azure services from the Azure portal. See the upcoming section, “Monitor and Manage Applications in Azure” for details.

## Create and Deploy an Azure Web Apps in Visual Studio

Azure web apps allow you to host scalable websites, service-oriented applications, dev-ops scenarios, and more. Web apps can be built on .NET, Java, PHP, Node.js, and Python. You can also access your data using SQL databases, MySQL, DocumentDB, Search, and MongoDB. Azure web apps include support for third-party products designed to help build websites, such as the content management systems (CMS) WordPress, Umbraco, Joomla, and Drupal. In this section, we focus on building and deploying an ASP.NET website to Azure using Visual Studio.

## The Azure Hosting Platform

The Azure web apps hosting technology is built on top of the fully managed PaaS environment. The PaaS environment (covered in the upcoming section, “Azure Cloud Services (PaaS)”) is a platform on which you can build applications without the overhead of managing the infrastructure on which they run. Azure web apps sit on top of this environment and allow you to leverage Azure cloud services in an easier way for building and hosting your web applications. This includes new applications as well as existing applications. (Even those with sticky sessions can be moved to this environment without changes.)

Azure web apps are run on a set of VMs shared as a resource pool in Azure (on your behalf). You don’t have control over these machines, nor do you want it. Instead, Azure takes care of all infrastructure concerns on your behalf (including automatic patching). Your app is isolated and hosted in VMs dedicated to your application. This ensures predictable performance and security isolation.

One of the biggest benefits of Azure hosting (outside of no infrastructure management) is scalability. You can easily scale your application platform to meet demand (and scale down when demand subsides). You do so from the Azure portal; it is as easy as moving a slider control. In fact, Azure has an AutoScale feature that allows you to increase the virtual instances (called nodes) running your application based on CPU consumption. If your application meets a target percentage of CPU consumption (you set the target), you can tell your app to run on additional nodes. Of course, AutoScale will also scale back down.

## Create the ASP.NET Application and Azure Hosting

Azure web apps can be created directly from the Azure portal interface (a website) or from within Visual Studio (for ASP.NET solutions). The portal interface allows deploying from a source code provider such as Visual Studio Online, GitHub, TeamCity, Hudson, or BitBucket. You can use these source control providers for continuous deployment during a dev-test scenario. Here, we cover creating directly from Visual Studio. (The portal interface is covered in upcoming sections.)

To get started, we will create a new ASP.NET application linked directly to an Azure web app. This will create the Visual Studio application project (and related source code) locally as well as set up an Azure web app to which we can deploy. You can also link (and deploy) an existing application to an Azure web app; we cover that scenario later in the chapter. The first step is File, New Project, where we select the Web node and an ASP.NET Web Application. Figure 12.6 shows an example of the first step in creating the web application project.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_501_0.png)

### FIGURE 12.6 You create a new Azure web app in Visual Studio the same way you would create any website in Visual Studio.

Visual Studio then brings up the New ASP.NET Project dialog, as shown in Figure 12.7. Notice the bottom-right corner. This is where you choose to automatically set up and link this project to an Azure cloud hosting environment as either a web app or a virtual machine. You can use the Manage Subscriptions link to select the subscription you intend to use by turning off other subscriptions from this dialog (refer to Figure 12.4). If you leave multiple subscriptions active, you are prompted for the subscription under which the web app should be hosted (see Subscription option in Figure 12.8).
