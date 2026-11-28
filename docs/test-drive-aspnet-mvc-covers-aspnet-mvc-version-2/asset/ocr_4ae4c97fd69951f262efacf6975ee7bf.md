# Using MVC Without Installing MVC

It's possible to have your MVC application run on a machine that does not have it installed. This might be the case if you're running in a hosted environment. In these cases, you'll need to take some additional steps. Add all the MVC libraries—System.Web.Mvc.dll, System.Web.Routing.dll, and System.Web.Abstractions.dll—to the lib directory. Next copy these files either using MSBuild or using Visual Studio's Solution Explorer to the bin directory. This will make sure that you don't need MVC to be installed for your application to run.

psexec.exe works off the remote computer's $Admin share to remove the need to manually install the server-side program.

To begin with, try to connect to your local machine to make sure everything is working prior to connecting to a remote machine. So in the examples below, just specify your computer's IP address to start.

After you download the zip file, place the psexec.exe executable in your Lib folder.

First it's important to test that the connection works between your local machine and the remote server. To do this, we'll use the Windows net command. The following is an example of connecting to a remote file share:

```
C:\Development\GetOrganized\Lib>
net use Z: \\192.168.0.100\$Admin /user:Administrator password
...
Drive Mounted Successfully.
```

Here we use the command net to mount the $Admin file share on the remote computer with the IP address of 192.168.0.100. To pass credentials, we specify the username Administrator and the password password. The drive successfully mounts, so we're clear to use psexec.exe.

Sometimes problems occur because of firewall restrictions. In these cases, make sure file sharing ports are open and there are no intermediary firewalls preventing file sharing from occurring. Generally, this works best if you're on the same domain or network, but it is possible to do this over the Internet.