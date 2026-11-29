# The .zip Method

If you have selected the .zip method, you will need to send your testers the following: YourApp .app compressed in a .zip file along with the file YourApp_AdHoc_Provisioning_Profile .mobileprovision.

I usually send these two files to testers via e-mail. Note, however, that some e-mail providers may not let you send the AppName.zip because it contains a binary file. If this is the case, upload your files to an FTP server and send your testers a link. Installing an Ad-Hoc build is much like installing a normal iPhone app.

+   1. If you have the .zip and .mobileprovision files in an e-mail, save them to a convenient location, such as your desktop.

+   2. Drag and drop the .mobileprovision file onto Library ➝ Applications in iTunes. On the Mac, you can just drag it to the iTunes icon in your dock (Figure 15-5 shows this in Windows).

+   3. Extract the .zip file. To do this, right-click the .zip file and select Extract All... (see Figure 15-6). Step through the wizard and accept the defaults by clicking Next. Windows Vista Users: The built-in Extract All... command corrupts the application so that it cannot be installed. You should try using a different zip program like WinZip or WinRar to extract the zip file.

+   4. Find the .app folder (usually AppName.app) (see Figure 15-7).

![](bbox=[0.09, 0.51, 0.29, 0.76])

![](bbox=[0.34, 0.55, 0.51, 0.76])

![](bbox=[0.55, 0.48, 0.95, 0.76])

+   5. Drag and drop the whole .app folder onto Library ➝ Applications in iTunes. On the Mac, you can just drag it onto the iTunes icon in the dock (refer back to Figure 15-5).

+   6. Verify that the application shows up in Library ➝ Applications. Note that it will not have its normal icon (see Figure 15-8).