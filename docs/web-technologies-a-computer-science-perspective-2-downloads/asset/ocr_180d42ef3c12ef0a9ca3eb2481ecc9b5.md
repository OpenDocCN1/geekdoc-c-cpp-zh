+   - Click "I accept the terms of the license agreement."
+   - Click Next.
+   - The default installation directory is /usr/java/j2sdk1.4.2_02/. To change this, click Change.
+   - Click Next to continue.
+   - Click Install, and wait while J2SDK is installed onto the computer.
+   - Click Finish to exit the installer.

# ## A.4 Web Server and XML Processing Tools

This section describes how to obtain and install the Java Web Services Developer Pack 1.3 (JWSDP 1.3) from Sun Microsystems; the examples in many chapters assume that you have installed either JWSDP 1.3 or a sufficiently similar product. The JWSDP includes a version of the Tomcat cat web server along with a number of Java packages that facilitate the processing and transmission of XML documents.

I have chosen to use JWSDP 1.3 as the server-side example software in part because a single download will provide you with a web server as well as APIs and other tools supporting web services. However, be advised that the Tomcat server included in JWSDP 1.3 may have unpatched security weaknesses. I strongly suggest running the server behind a firewall that blocks access to the server ports (primarily port 8080 in the default installation). In addition, you may want to configure the server itself to accept connections only from your machine, as outlined in Section 1.7.6. It is also prudent to stop your server each time you are finished using it, which will reduce the amount of time that your server is exposed to potential software attacks.

# ## A.4.1 Installing JWSDP 1.3

+   - Download the appropriate JWSDP file from http://java.sun.com/webservices/downloads/1.3/index.html for your operating system: jwsdp-1_3-windows-i586.exe for Windows, or jwsdp-1_3-unix.sh for Linux (or Mac OS X). (These files are approximately 27 Mbyte each, so you will need a high-speed Internet connection for this download.)
+   - Execute the file:
+     Windows: Double-click the jwsdp-1_3-windows-i586.exe application icon.
+     Linux: Open a terminal window, change to the directory where you downloaded the installer, type chmod 755 jwsdp-1_3-unix.sh to make the file executable, and type ./jwsdp-1_3-unix.sh to execute it.
+   - Click the Next button to continue from the Introduction screen.
+   - Click the APPROVE radio button to accept the license agreement, and click “Next.”
+   - If the installer now displays a directory for an appropriate version of Java, click the Next button to continue. Otherwise, click Browse to locate the directory containing your J2SE installation (you must use version 1.4.1 or later version of 1.4), or follow the instructions of the previous section to install an appropriate version of the JDK before continuing.
+   - Click the Next button to accept the default installation directory.
+     Windows: This will normally be C:\jwsdp-1_3.