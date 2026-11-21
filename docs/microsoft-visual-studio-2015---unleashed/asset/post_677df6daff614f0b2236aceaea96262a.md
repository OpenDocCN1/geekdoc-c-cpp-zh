
your site and Azure.

Deployment—Set up continuous deployment from a source repository to your website. You can choose deployment from Visual Studio Online, GitHub, and others.

Pricing tier—Shows your pricing tier and thus your available node instances. Here you can upgrade tiers to take advantage of custom domains, SSL, more storage, website staging, and the Auto scale feature. See Figure 12.27 for an example of the Azure web app tiers available and their differences.

| | P1 Premium (Preview) | P2 Premium (Preview) ★ | P3 Premium (Preview) | S1 Standard ★ | S2 Standard | S3 Standard | B1 Basic ★ | B2 Basic | B3 Basic | F1 Free | D1 Shared* |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **Cores** | 1 Core | 2 Core | 4 Core | 1 Core | 2 Core | 4 Core | 1 Core | 2 Core | 4 Core | - | - |
| **RAM** | 1.75 GB RAM | 3.5 GB RAM | 7 GB RAM | 1.75 GB RAM | 3.5 GB RAM | 7 GB RAM | 1.75 GB RAM | 3.5 GB RAM | 7 GB RAM | | |
| **Storage** | 250 GB Storage | 250 GB Storage | 250 GB Storage | 50 GB Storage | 50 GB Storage | 50 GB Storage | 10 GB Storage | 10 GB Storage | 10 GB Storage | | |
| **Features** | BizTalk Services 250 GB Storage Up to 20 instances * Subject to availability 20 slots 50 times daily Backup Traffic Manager Geo availability | BizTalk Services 250 GB Storage Up to 20 instances * Subject to availability 20 slots 50 times daily Backup Traffic Manager Geo availability | BizTalk Services 250 GB Storage Up to 20 instances * Subject to availability 20 slots 50 times daily Backup Traffic Manager Geo availability | 5 SNI, 1 IP Custom domains / SSL Up to 10 instances Daily Backup 5 slots Web app staging Traffic Manager Geo availability | 5 SNI, 1 IP Custom domains / SSL Up to 10 instances Daily Backup 5 slots Web app staging Traffic Manager Geo availability | 5 SNI, 1 IP Custom domains / SSL Up to 10 instances Daily Backup 5 slots Web app staging Traffic Manager Geo availability | Custom domains Up to 3 instances Manual scale | Custom domains Up to 3 instances Manual scale | Custom domains Up to 3 instances Manual scale | | |
| **Price** | 74.40 USD/MONTH (ESTIMATED) | 148.80 USD/MONTH (ESTIMATED) | 297.60 USD/MONTH (ESTIMATED) | 74.40 USD/MONTH (ESTIMATED) | 148.80 USD/MONTH (ESTIMATED) | 297.60 USD/MONTH (ESTIMATED) | 55.80 USD/MONTH (ESTIMATED) | 111.60 USD/MONTH (ESTIMATED) | 223.20 USD/MONTH (ESTIMATED) | | |
| **Footer** | | | | | | | | | | - Shared infrastructure | - Shared infrastructure |

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_520_0.png)

FIGURE 12.27 The Azure web app pricing tiers control access to the many features of Azure web apps.

## The Website Toolbar

The Azure web app blade contains a toolbar at the top of the page. This is useful for managing your running website. Figure 12.28 highlights this toolbar. You can use the Stop and Start buttons to control if the site is up and running. Restart cycles your service and resets the running instance. The options on the Azure web app toolbar are listed next (from left to right on the toolbar):

- **Settings**—Used to define the many settings of your web app, including authentication, SSL, backups, extensions, and more.
- **Tools**—Used to access tools for working with your site such as Log Stream, Console, Process Explorer, and Troubleshoot.
- **Browse**—Used to browse to your running site.
- **Start**—Used to start your site if it is currently stopped.
- **Stop**—Used to turn off your site.
- **Swap**—Used to swap content and configuration from one Azure site to another. This is useful if you have a dev site you want to promote to staging, for example.
- **Restart**—Used to restart (stop and start) your website hosting process.
- **Delete**—Used to delete the website.
- **Get publish profile**—Used to download your publish profile for import into Visual Studio (or similar tool) for publishing. Note that Visual Studio can also just reach out to your Azure instance and get this information provided you have the right credentials.
- **Reset publish profile**—Used to reset your website publishing profile if information has changed. The publish profile gives tools like Visual Studio all it needs to publish a site directly to your Azure instance.
- **Change app service plan**—Used to upgrade or downgrade your hosting plan. (Refer to Figure 12.27 for web app plans.)
- **Buy Domains**—Used to purchase custom domains and SSL.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_521_0.png)

FIGURE 12.28 Use the Azure web app toolbar to start and stop your running website.

## Creating a Database

The Azure web app blade allows you to easily add a SQL database or a MySQL database to your website. Of course, you can add these and other data storage and access services directly from the Azure home page and then configure their access using the other features of Azure. However, here we will walk through the scenario of adding a SQL database to your Azure web app.

You use the New button on top left of the web app blade (refer to Figure 12.28) to get started adding a SQL database to your web app. This brings up the Create blade where you can select Data + Storage from the available categories. You can then select SQL Database from the possibilities as shown in Figure 12.29.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_522_0.png)

FIGURE 12.29 Use Add from the website toolbar to add a SQL database to your Azure web app.

The next step is to provide additional details about your database. Here you define the name of your database, your pricing tier, resource group, server, and more. Figure 12.30 shows an example. In this case, the database name is set to vsunleashedDb; the pricing tier is set to B Basic. Notice too that this database uses the Adventure Works sample database; this sample database is an option inside Azure. Figure 12.31 shows the process of selecting (or in this case, creating) a database server for hosting the database.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_523_0.png)

FIGURE 12.30 There are many options required to set up your SQL database.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_523_1.png)

FIGURE 12.31 You can select an existing server or create a new one to host your database.

Azure will now provision your database and link it correctly to your Azure web app. You can view provisioning progress using the notifications from the Startboard. Once it’s complete, you can view, monitor, and manage the SQL database from the Azure portal. To do so, you can browse to the database using the Browse button in the portal. Figure 12.32 shows accessing a SQL database from Browse, Recent. You can also filter the browse list by type (such as SQL Server).

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_524_0.png)

FIGURE 12.32 Use the portal to view your SQL database.

Figure 12.33 shows the database up and running in Azure (and the related management Startboard). From here you can view and configure resource utilization, failed connections, events, alerts, geo replication, and more. Notice the button Open in Visual Studio. This allows you to open the database directly inside Visual Studio (more on this to come).

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_525_0.png)

FIGURE 12.33 Manage a SQL database using the Azure portal.

## Deploying to the New Environment from Visual Studio

Visual Studio makes it easy to deploy and work with the application once your Azure hosting environment is set up. To do so, you follow the steps discussed previously in the chapter in the section, “Set Up an Existing Application to Publish to an Azure web app.”

## Monitor and Manage Applications in Azure

You monitor and manage your Azure services in the same management portal shown earlier (portal.azure.com). Here you can monitor, stop, and start running services. You can also add new services and delete existing ones. In addition, this is where Azure provides detailed information about things happening in your hosted environment, such as logging, storage usage, and billing. Refer to the section “Configuring Your New Azure web app” for basic information on configuring your website.
