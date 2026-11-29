![](bbox=[0.102, 0.102, 0.731, 0.472])

Figure 9.26 Add Web Reference dialog box.

The second way needs you first to run the Web Service, and then copy its URL and paste it to the URL box in this dialog if you did not deploy that Web Service to IIS. If you did deploy that Web Service, you can directly type that URL into the URL box in this dialog.

Because we developed our Web Service using the File System on our local computer, and we have not deployed our Web Service to IIS, we must use the second way to find our Web Service. Open our Web Service project and click on the Start Debugging button to run it. Copy the URL from the Address bar and then switch back to our client project WinClientSQLSelect, and paste that URL into the URL box in the Add Web Reference dialog. Click on the Go button to allow the Visual Studio.NET 2008 begin to search it. When the Web Service is found, the name of our Web Service is displayed in the right pane, which is shown in Figure 9.26.

Alternatively you can change the name for this Web reference from localhost to any meaningful name such as ws_SQLSelect in our case. Click on the Add Reference button to add this Web Service as a reference to our new client project. Click on the Close button from our Web Service built-in Web interface window to terminate our Web Service project.

Immediately you can find that the Web Service ws_SQLSelect, which is under the folder Web References, has been added into the Solution Explorer window in our project. This reference is the so-called Web Service proxy class.

Next let's develop our graphic user interface by adding useful controls to interface to our Web Service and to display the queried information.