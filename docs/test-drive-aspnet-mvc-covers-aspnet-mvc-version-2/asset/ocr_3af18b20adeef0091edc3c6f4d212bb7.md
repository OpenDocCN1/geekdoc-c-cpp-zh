this on line 19. This will make sure that your paths work when you execute remote commands.

Next, we use Process.Start() to execute the command-line tool. In the happy path, all things go well, and we return true on line 27. If something exceptional happens, we use the MSBUILD logger to record the error on line 31. This code is fairly brittle because it does not validate all the properties. For your tasks, you could craft something more robust.

Once you've compiled the task into a DLL, you need to reference it in your build file like so:

```
<UsingTask TaskName="RemoteTask"
AssemblyFile="GetOrganized\bin\GetOrganized.dll" />
```

The UsingTask element imports your custom task into the build file. If we compiled the custom task as part of the sample project, GetOrganized, then the assembly would be GetOrganized.dll.

With the remote task available, we need to add to the Ftp target in our build file. This will fix the problem we had in the previous section of psexec.exe not being able to find our build file.

After the target is finished uploading the zip file to the remote location, we'll want it to execute a yet to be created MSBuild target called Publish.

```
<Target Name="Ftp" DependsOnTargets="Compile">
//omit previous code
<FtpUpload LocalFile="Build.bat"
RemoteUri="ftp://192.168.0.1/" RemoteFiles="Build.bat" />
<FtpUpload LocalFile="Build.msbuild"
RemoteUri="ftp://192.168.0.1/" RemoteFiles="Build.msbuild" />
<FtpUpload LocalFile="lib\MSBuild.Community.Tasks.dll"
RemoteUri="ftp://192.168.0.1/"
RemoteFiles="MSBuild.Community.Tasks.dll" />
<FtpUpload LocalFile="lib\MSBuild.Community.Tasks.targets"
RemoteUri="ftp://192.168.0.1/"
RemoteFiles="MSBuild.Community.Tasks.targets" />
<RemoteTask RemoteIP="192.168.0.1"
Username="Administrator"
Password="Password"
```