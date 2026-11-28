```
ExecutableLocation="lib"
RemoteCommand="C:\Development\GetOrganized\Build.bat"
WorkingDirectory="C:\Development\GetOrganized"
Parameters="Publish" />
25
</Target>
```

The first time this runs, no build file will exist on the remote machine. We need to upload four additional files. This includes the Build.bat, our abbreviation for running our project's custom build file. Build.msbuild is the build file itself. Finally, we need to include the MSBuild community tasks, MSBuild.CommunityTasks.dll, along with the build file, MSBuild.CommunityTasks.targets, from the lib folder.

On line 18, we invoke RemoteTask. We set each of the parameters to connect with our remote server and execute the Publish target on the remote machine.

Next, we'll add this new target for publishing so that when the remote call happens, we don't get a "Target not found" error:

![](bbox=[0.105, 0.455, 0.355, 0.475])

```
<Target Name="Publish">
<Unzip ZipFileName="GetOrganized.zip"
TargetDirectory="C:\inetpub\GetOrganized" />
<CallTargets Targets="LocalDeploy"/>
</Target>
```

The Publish target first unzips the contents of the file. It then runs the local deploy target using the CallTargets task. This will reuse our work from the LocalDeploy target to publish the site remotely.

Success! Your site can now be automatically deployed both locally and remotely, saving you hours of time having to repeat this process manually. Now that you have a handle on the overall process, check out an open source project called CM.NET.6 This project aims to provide best-practice build and deployment scripts for MSBuild and Nant. With the knowledge you've gained in this chapter, going through the build scripts and using them for your next project will save you even more time.

We now have our build and deployment automated. With the basics of build automation in hand, you're now set up nicely to start using

6. http://wiki.github.com/bboys/CM.NET/