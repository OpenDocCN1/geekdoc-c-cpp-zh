
Since the forward slash works in Java command lines for both Linux and Windows systems, I will show all Java commands in this format. I will also sometimes show file paths in this format even when I'm talking about something other than a Java command line. For example, I might say "place this file in the `WEB-INF/src` directory." If you are using a Windows system, you should replace forward slashes with backslashes in contexts such as this.

## A.2 Browser Software

The examples in this textbook were tested using Mozilla 1.4; later versions of Mozilla should work similarly (preliminary testing with Mozilla 1.7 showed no obvious differences). Because versions of Netscape 7 are closely related to the Mozilla products, the examples should work with these browsers as well. Firefox 1.0 is also closely related and intended to be standards-compliant, although it does not automatically include some of the components (such as the JavaScript debugger) that are bundled with Mozilla. Finally, most examples will work with IE6, except as noted in the text.

At the time of this writing, Mozilla 1.x browsers can be obtained from http://www.mozilla.org/releases/. From this page, select the version of the browser you wish to install, click on the Release Notes link, then click on the Installation Instructions link appropriate to your system. Follow these instructions to install Mozilla. I recommend using the Full installer to ensure that you obtain all of the components mentioned in this textbook.

It is important to note that if you choose to use an older browser (such as Mozilla 1.4) for development and testing of Web software, you should avoid using the browser to surf the Web. Security holes discovered in older browsers are often only patched in later versions of the browser software, so using an older version of a browser leaves you vulnerable to known software attacks. At the time of this writing, the SeaMonkey™ project (http://www.mozilla.org/projects/seamonkey/) is releasing software based on the Mozilla suite and is patching security flaws as they are discovered.

## A.3 Java

The web server software described in this textbook requires Java 1.4.1 or a later version of Java 1.4. The server software does not work properly with servlets compiled with versions of Java following 1.4, such as J2SE 5.0 (JDK 1.5). This section explains how to check your Java version and install an appropriate version if needed.

### A.3.1 Determining Your Java Version

You can verify the version of Java running on your machine by entering the command `java -version` at a command prompt. If the version is 1.4.0 or earlier, you will need to install a newer version of Java as outlined in the next section. If the version is 1.5 or newer and you do not also have an appropriate 1.4 version installed, you will also need to install another version as described.

Your machine should also have a Java SDK installed, which includes the compiler and other tools, and not merely a JRE (Java Runtime Environment). Type `javac -help` at a command prompt to verify that you have a compiler. You should see a list of compiler options. If not, follow the instructions in the next section to install a Java SDK.

### A.3.2 Installing the Java SDK

I used the Java 2 SDK version 1.4.2 (J2SE 1.4.2) platform for the examples in this textbook; J2SE 1.4.1 should also work. These instructions specifically apply to the J2SE 1.4.2 version.

After you have completed installing the J2SE software as outlined in the following, use the test in the previous section to ensure that the correct version of Java is being accessed. If not, modify the PATH environment variable appropriately to ensure that the bin subdirectory of your new Java installation directory appears before any other Java installation directories.

#### Windows XP

- Navigate to http://java.sun.com, and download the version of J2SDK 1.4.2 without the NetBeans™ development environment. Save this file to your desktop. (You can use either the standard installer or the offline installer.)
- Double-click the j2sdk-1_4_2_<version>-windows-i586-p.exe icon (the first star (*) will be a revision number such as .05, and the second will be the string -1ftw if you downloaded the online installer).
- Click the “I accept the terms in the license agreement” radio button.
- Click Next.
- The default installation directory is C:\j2sdk1.4.2_\. To change this, click Change and select a different directory. You can also modify the features to be downloaded (I recommend obtaining all subfeatures for both the development tools and the run-time environment). Click next to continue.
- Select only the Mozilla browser, unless you also want this SDK to be used with other browsers. Click Next to continue.
- Click Install, and wait while J2SDK is installed onto the computer.
- Click Finish to exit the installer.

#### Linux

- Navigate to http://java.sun.com, and download a version of J2SDK 1.4.2 without the NetBeans™ development environment.
- Open a terminal window.
- In the terminal window, cd to the directory where you downloaded the installer.
- In the terminal window, type

  ```
  chmod 755 j2sdk-1_4_2_*-linux-i586.bin
  ```

  in order to make the downloaded file executable (replace the * with the appropriate version number for the file you downloaded).
- In the terminal window, type

  ```
  ./j2sdk-1_4_2_02-linux-i586.bin
  ```

- Click "I accept the terms of the license agreement."
- Click Next.
- The default installation directory is /usr/java/j2sdk1.4.2_02/. To change this, click Change.
- Click Next to continue.
- Click Install, and wait while J2SDK is installed onto the computer.
- Click Finish to exit the installer.

## A.4 Web Server and XML Processing Tools

This section describes how to obtain and install the Java Web Services Developer Pack 1.3 (JWSDP 1.3) from Sun Microsystems; the examples in many chapters assume that you have installed either JWSDP 1.3 or a sufficiently similar product. The JWSDP includes a version of the Tomcat web server along with a number of Java packages that facilitate the processing and transmission of XML documents.

I have chosen to use JWSDP 1.3 as the server-side example software in part because a single download will provide you with a web server as well as APIs and other tools supporting web services. However, be advised that the Tomcat server included in JWSDP 1.3 may have unpatched security weaknesses. I strongly suggest running the server behind a firewall that blocks access to the server ports (primarily port 8080 in the default installation). In addition, you may want to configure the server itself to accept connections only from your machine, as outlined in Section 1.7.6. It is also prudent to stop your server each time you are finished using it, which will reduce the amount of time that your server is exposed to potential software attacks.

### A.4.1 Installing JWSDP 1.3

- Download the appropriate JWSDP file from http://java.sun.com/webservices/downloads/1.3/index.html for your operating system: jwsdp-1_3-windows-i586.exe for Windows, or jwsdp-1_3-unix.sh for Linux (or Mac OS X). (These files are approximately 27 Mbyte each, so you will need a high-speed Internet connection for this download.)
- Execute the file:
  - Windows: Double-click the jwsdp-1_3-windows-i586.exe application icon.
  - Linux: Open a terminal window, change to the directory where you downloaded the installer, type chmod 755 jwsdp-1_3-unix.sh to make the file executable, and type ./jwsdp-1_3-unix.sh to execute it.
- Click the Next button to continue from the Introduction screen.
- Click the APPROVE radio button to accept the license agreement, and click “Next.”
- If the installer now displays a directory for an appropriate version of Java, click the Next button to continue. Otherwise, click Browse to locate the directory containing your J2SE installation (you must use version 1.4.1 or later version of 1.4), or follow the instructions of the previous section to install an appropriate version of the JDK before continuing.
- Click the Next button to accept the default installation directory.
  - Windows: This will normally be C:\jwsdp-1_3.
