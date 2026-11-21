# The WCF Test Client window

![](bbox=[0.15, 0.1, 0.83, 0.45])

# How to test a WCF service

+   - Start by setting the .svc file for the service as the start page for the application. Then, click the browser name in the Standard toolbar or press F5. That causes Visual Studio to display the WCF Test Client window for the service.

+   - To test a service operation, double-click on the operation in the left pane of the window to display a tab for the operation in the right pane of the window. Then, enter any required parameters for the operation in the Request section of the tab and click the Invoke button. If you get a security warning, click OK. The Response pane will then show the data that’s returned by the operation.

+   - You can view the XML for the response by clicking on the XML tab in the lower left corner of the right pane of the WCF Test Client window

# How to view information about a WCF service in a browser

+   - Right-click the .svc file for the service and select View in Browser, or open a browser and type the URL shown at the top of the left pane of the Test Client window, just below My Service Projects. Either way, a Service page is displayed.

# Description

+   - WCF automatically exposes an asynchronous version of each of your methods. However, the WCF Test Client hasn’t been updated to allow you to test them.