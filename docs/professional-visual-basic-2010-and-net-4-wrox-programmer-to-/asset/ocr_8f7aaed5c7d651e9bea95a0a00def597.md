Whether the Web role works using HTTP, HTTPS, or a combination of the two — If your application receives any secure information from the user, you should use HTTPS. Otherwise, HTTP should be good enough for most uses.

In addition, you configure the endpoints using the Endpoints tab of the configuration (see Figure E-15). This tab enables you to define the ports used by the Web role, as well as the certificate to use for HTTPS.

![](bbox=[0.09, 0.2, 0.42, 0.42])

![](bbox=[0.45, 0.2, 0.87, 0.42])

# FIGURE E-14

# FIGURE E-15

You use the Settings tab to define any additional settings for your project, just as you do for other projects. However, while you’re working in the development environment, it’s a good idea to set the application to use the connection strings appropriate to the development environment rather than attempt to access the services deployed to the cloud. Click the Add Setting button, and name the new setting DataConnectionString, and the type ConnectionString. Click the ellipses on the value property to display the Storage Connection String dialog (see Figure E-16).

![](bbox=[0.45, 0.46, 0.88, 0.65])

For now, select the first option, “Use development storage.” As you can probably guess, when it comes time to deploy this application to the cloud, you will need to enter your credentials in order to access the services. Once you have saved the setting, the Settings tab should appear like Figure E-17.

![](bbox=[0.09, 0.74, 0.71, 0.92])

# FIGURE E-17