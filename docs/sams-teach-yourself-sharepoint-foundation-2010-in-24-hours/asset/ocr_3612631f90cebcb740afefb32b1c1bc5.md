> > **Did you Know?** You have the opportunity to unselect the Run the ... Configuration Wizard in case you might be installing SPF 2010 on several machines in a farm. (This is, however, more likely with SPS 2010.) Then it is best to have the software installed on all the servers in the farm first and then run the Configuration Wizard on all servers.

As the software is installed on the server, a screen advises you that several services (such as IIS) need to be stopped and started as part of the process. Then, there is a long process of 10 configuration steps; patience is required particularly on steps 2 and 8. Progress is shown, though.

+   4. Finally, a Configuration Successful screen appears, and the installation and configuration are complete.

Before the default website can be opened, the user needs to log in (see Figure 2.9).

FIGURE 2.9 Connecting to SPF1

![](bbox=[0.33, 0.46, 0.73, 0.62])

The only user we have available at the moment is the Administrator. Enter both Administrator and the password, and you see the website (see Figure 2.10).

> > **By the Way** If at this stage you are asked to configure IE8, specify as little as possible. (This is a server, after all.) If, because you specifying IE8 before the site appears, you get an error, just type http://spf1 in the browser, and you get the correct screen (see Figure 2.10).

You need to check one final thing: Make sure that you have an Administration Site. To do this, follow these steps:

+   1. Go to Start and select SharePoint 2010 Central Administration (see Figure 2.11).