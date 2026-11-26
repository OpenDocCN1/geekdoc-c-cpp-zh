Before you can start the User Profile Synchronization Service, you must create a User Profile Service application. You can do this by running the configuration wizard, by running a PowerShell script, or by using the GUI in Central Administration. You must configure a valid My Site Host as well.

Inside Central Administration, click System Settings then Manage Services on Server in the Servers section. Toward the bottom of the list (Figure 14-17), find User Profile Service and start the service (assuming the status is not at Started). Directly under that service is User Profile Synchronization Service. Click Start for the sync service and the screen shown in Figure 14-18 will appear.

| User Profile Service | Started | Stop |
| User Profile Synchronization Service | Started | Stop |

# FIGURE 14-17

![](bbox=[0.056, 0.36, 0.75, 0.58])

# FIGURE 14-18

For the User Profile Application drop-down list, select the User Profile Service application created in the previous steps. After entering the password for the service account, click OK to be returned to the list of services on the server.

> Do not proceed any further until the User Profile Synchronization Service status has changed from Starting to Started (Figure 14-19). Some in the SharePoint community recommend an iisreset/noforce and even a server reboot at this point (http://www.harbar.net/articles/sp2010ups.aspx).

| User Profile Service | Started | Stop |
| User Profile Synchronization Service | Started | |
| Visio Graphics Service | Started | Stop |
| Web Analytics Data Dimension Service | Started | Stop |

# FIGURE 14-19