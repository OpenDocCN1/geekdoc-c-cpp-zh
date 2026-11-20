
## Chapter 2: Download & Install Node.js

To start building your Node.js applications, the first step is the installation of the node.js framework. The Node.js framework is available for a variety of operating systems right from Windows to Ubuntu and OS X. Once the Node.js framework is installed you can start building your first Node.js applications.

Node.js also has the ability to embedded external functionality or extended functionality by making use of custom modules. These modules have to be installed separately. An example of a module is the MongoDB module which allows you to work with MongoDB databases from your Node.js application.

### How to install node.js

The first steps in using Node.js is the installation of the Node.js libraries on the client system. To perform the installation of Node.js, perform the below steps:

**Step 1)** Go to the site **https://nodejs.org/en/download/** and download the necessary binary files. In our example, we are going to download the 32-bit setup files for Node.js.

![](img/cbcb6538723209554d9dc578069d9e55_11_0.png)

**Step 2)** Double click on the downloaded .msi file to start the installation. Click the Run button in the first screen to begin the installation.

![](img/cbcb6538723209554d9dc578069d9e55_12_0.png)

Click the Run button

Step 3) In the next screen, click the "Next" button to continue with the installation.

![](img/cbcb6538723209554d9dc578069d9e55_12_1.png)

Click the Next button

Step 4) In the next screen, Accept the license agreement and click on the Next button.

### End-User License Agreement

Please read the following license agreement carefully

Node.js is licensed for use as follows:

Copyright Node.js contributors. All rights reserved.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject

Accept the license agreement and click the Next

Step 5) In the next screen, choose the location where Node.js needs to be installed and then click on the Next button.

- 1. First enter the file location for the installation of Node.js. This is where the files for Node.js will be stored after the installation.
- 2. Click on the Next button to proceed ahead with the installation.

### Node.js Setup

### Destination Folder

Choose a custom location or click Next to install.

Install Node.js to:

C:\Program Files (x86)\nodejs\

Enter the file location for the installation

Click on the Next button

Step 6) Accept the default components and click on the next button.

### Node.js Setup

### Custom Setup

Select the way you want features to be installed.

Accept the default components and click on Next

Step 7) In the next screen, click the Install button to start the installation.

### Node.js Setup

### Ready to install Node.js

Click Install to begin the installation. Click Back to review or change any of your installation settings. Click Cancel to exit the wizard.

Click the Next button to begin the installation

Step 8) Click the Finish button to complete the installation.

### Node.js Setup

### Completed the Node.js Setup Wizard

Click the Finish button to exit the Setup Wizard.

Node.js has been successfully installed.

Click the Finish button to complete the installation

### Installing node through a package manager

The other way to install Node.js on any client machine is to use a "package manager".

On windows, the node package manager is known as Chocolatey. It was designed to be a decentralized framework for quickly installing applications and tools that you need.

To install Node.js via Chocolatey, the following steps need to be performed.

**Step 1) Installing Chocolatey** - The Chocolatey website (**https://chocolatey.org/**) has very clear instructions on how this framework needs to be installed.

- The first steps is to run the below command in the command prompt windows. This command is taken from the Chocolatey web site and is the standard command for installing Node.js via Chocolatey.
- The below command is a PowerShell command which calls the remote PowerShell script on the Chocolatey website. This command needs to be run in a PowerShell command window.
- This PowerShell script does all the necessary work of downloading the required components and installing them accordingly.

```
@powershell -NoProfile -ExecutionPolicy Bypass -Command "iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))" && SET PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin
```

```
WARNING: You can safely ignore errors related to missing log files when
'upgrading from a version of Chocolatey less than 0.9.9.
'Batch file could not be found' is also safe to ignore.
'The system cannot find the file specified' - also safe.

chocolatey.nupkg file not installed in lib.
Attempting to locate it from bootstrapper.
PATH environment variable does not have D:\ProgramData\chocolatey\bin in it. A
ing...

Chocolatey (choco.exe) is now ready.
You can call choco from anywhere, command line or powershell by typing choco.
Run choco /? for a list of functions.
You may need to shut down and restart powershell and/or consoles
first prior to using choco.

Ensuring chocolatey commands are on the path
Ensuring chocolatey.nupkg is in the lib folder
```

Step 2) The next step is to install Node.js to your local machine using the Chocolatey package manager. This can be done by running the below command in the command prompt.

```
cinst nodejs install
```

```
nodejs.install v5.2.0
The package nodejs.install wants to run 'chocolateyInstall.ps1'.
Note: If you don't run this script, the installation will fail.
Note: To confirm automatically next time, use '-y' or consider setting
'allowGlobalConfirmation'. Run 'choco feature -h' for more details.

Do you want to run the script?
(1) yes
(2) no
(3) print
yes

Downloading nodejs.install 64 bit
  from 'https://nodejs.org/dist/v5.2.0/node-v5.2.0-x64.msi'
Installing nodejs.install...
nodejs.install has been installed.
The install of nodejs.install was successful.
```

If the installation is successful, you will get the message of the successful installation of Node.js.

Note: If you get an error like
"C:\ProgramData\chocolatey\lib\libreoffice\tools\chocolateyInstall.ps1" Then manually
create the folder in the path

### Running your first Hello world application in Node.js

Once you have downloaded and installed Node.js on your computer, lets try to display "Hello World" in a web browser.

Create file Node.js with file name firstprogram.js

```
var http = require('http');

http.createServer(function (req, res) {
    res.writeHead(200, {'Content-Type': 'text/html'});
    res.end('Hello World!');
}).listen(8080);
```

### Code Explanation:

- 1. The basic functionality of the "require" function is that it reads a JavaScript file, executes the file, and then proceeds to return an object. Using this object, one can then use the various functionalities available in the module called by the require function. So in our case, since we want to use the functionality of http and we are using the require(http) command.
- 2. In this 2nd line of code, we are creating a server application which is based on a simple function. This function is called, whenever a request is made to our server application.
- 3. When a request is received, we are asking our function to return a "Hello World" response to the client. The writeHead function is used to send header data to the client and while the end function will close the connection to the client.
- 4. We are then using the .listen function to make our server application listen to client requests on port no 8080. You can specify any available port over here.

### Executing the code

Step 1) Save the file on your computer: C:\Users\Your Name\firstprogram.js

Step 2) In the command prompt, navigate to the folder where the file is stored. Enter the command

```
Node firstprogram.js
```
