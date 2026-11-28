
MSBuild.Community.Tasks.Targets. The latter is an MSBuild file that imports all custom tasks.

The NUnit task uses the nunit-console.exe. We covered how to use this command-line utility in Section 2.2, Watching the Test Fail, on page 39. Getting this MSBuild task working means you'll also need to add the following files to your Lib folder from NUnit: nunit-console.exe, nunit.core.dll, nunit-console-runner.dll, nunit.util.dll, and nunit.core.interfaces.dll.

With those files in place, we can reference the custom tasks in our build file:

```
Download BuildAndDeploy.Build.msbuild

<PropertyGroup>
  <MSBuildCommunityTasksPath>..\MSBuildCommunityTasksPath</MSBuildCommunityTasksPath>
</PropertyGroup>
<Import Project="Lib\MSBuild.Community.Tasks.Targets" />
```

Here we use the import element to reference the MSBuild.Community.Tasks.Targets for the additional tasks. We also had to add a property to point those target tasks to the right directory. The directory we specify here is . because the file we're importing, MSBuild.Community.Tasks.Targets, is in the same directory as all the community task DLLs and the NUnit binaries. Now we'll add the NUnit target and task.

```
Download BuildAndDeploy.Build.msbuild

<Target Name="Test" DependsOnTargets="Compile;Migrate">
  <NUnit Assemblies="Test.Unit\bin\Debug\Test.Unit.dll;
    Test.Persistence\bin\Debug\Test.Persistence.dll"
    ToolPath="lib" />
</Target>
```

The NUnit task takes the Assemblies where your unit tests are. In this case, we're using two projects and separating them by a semicolon. This will run all the NUnit tests and output the results to the screen. There are other options with this task that will allow you to output the result as XML, which is useful for continuous integration servers to report on. Note that we need to add the property ToolPath to point the task to the lib directory where nunit-console.exe and the other NUnit files are located.

With both database migrations and tests running, it's time to deploy the site to our local IIS to see how to bring it one step closer to production.

## Deploying Locally to IIS

With the site compiled, tested, and database ready, it's time to deploy it to IIS. Deploying to IIS instead of the Visual Studio Cassini web server is important because that is what it will use in production.

We've already installed the Tigris Community MSBuild tasks, which have all the tasks we need. Let's add those tasks to a deploy target:

```
<Target Name="LocalDeploy" DependsOnTargets="Compile;Migrate">
  <PropertyGroup>
    <VirtualDirectory>C:\inetpub\GetOrganized</VirtualDirectory>
    <VirtualDirectoryName>GetOrganized</VirtualDirectoryName>
  </PropertyGroup>
  <WebDirectoryDelete VirtualDirectoryName="$(VirtualDirectoryName)"
    ContinueOnError="true" />
  <RemoveDir Directories="$(VirtualDirectory)" />
  <ItemGroup>
    <WebFiles Include="GetOrganized\*.*" Exclude="*.svn\*.*" />
  </ItemGroup>
  <Copy SourceFiles="@(WebFiles)"
    DestinationFolder="$(VirtualDirectory)\%(RecursiveDir)" />
  <WebDirectoryCreate VirtualDirectoryName="$(VirtualDirectoryName)"
    VirtualDirectoryPhysicalPath="$(VirtualDirectory)" />
</Target>
```

Here we define a couple of properties using the PropertyGroup element. Properties are like member variables. The first we create is VirtualDirectory, which is for the physical directory where the website is located. VirtualDirectoryName is the name of the virtual directory we access through IIS. In this example, we'd be accessing the URL http://localhost/GetOrganized.

Targets should be repeatable, so we need to begin by removing the website if it exists. On line 9, we use the WebDirectoryDelete task. We also use the RemoveDir task to delete the contents of the physical directory. We also set the property ContinueOnError to true, because the first time this task runs, there will be no directory to delete, and we don't want it to fail during the rest of the task.

Finally, we use the Copy task to move the new site over on line 15. This also re-creates the directory structure. We need to add an ItemGroup with the wildcard **/* to recursively copy all the files. We also will want to exclude special files like source control—in this case Subversion—by adding the *.svn* to the Exclude attribute. This is referenced as @(WebFiles) in the copy command. Note the use of %(RecursiveDir) to the Copy task. This lets the Copy task know that you want to preserve the directory structure from the source it is copied from. We then use the WebDirectoryCreate task to build a virtual directory.

This deploys the site locally. However, you might get the error message Login failed for user ‘(MACHINE NAME)\ASPNET’, because some versions of IIS will try to run as the user ASPNET, which won’t have access to the database. To correct this, add ASPNET as a database user through SQL Server Management Studio. Simply add the db_owner under User Mappings tab.

Now we’ll fix up the All target to complete all the targets we’ve created so far:

```
Download BuildAndDeploy\Build.msbuild
<Target Name="All"
        DependsOnTargets="Compile;Migrate;Test;LocalDeploy" />
```

Specifying the default targets in this order allows us to invoke MSBuild without specifying any parameters. It’s important to note how we migrate the database before running tests. This is because we want to make sure the database is in the correct state for the persistence tests.

To make it one step easier to run your command-line build, you might find it useful to wrap your MSBuild in a bat file. For example, you could have a filename build.bat that looks like this:

```
Download BuildAndDeploy\build.bat
C:\Windows\Microsoft.NET\Framework\v3.5\MSBuild.exe Build.msbuild /t:%1
```

This way, you can avoid the path to MSBuild and your build file itself. The %1 is the batch file notation for the first parameter you pass to build.bat. This allows you to pass any target to run, like Deploy, if you didn’t want to run the full test suite.

Now that we have a fully functional build file, there are some nuances of getting deployments working depending on which version of IIS you’re using. The next few sections address each version of the Windows operating system and its corresponding version of IIS.

## Microsoft's Web Deployment Tool

This tool is another way to deploy your site to multiple servers. It is downloadable from Microsoft's site or using the Web Installer Platform.* Although it cannot be automated via MSBuild, it does make the process simpler than doing it manually via the command prompt. A useful thing about this tool is that the 1.1 version supports running a SQL script against a remote database.

- 4. http://www.iis.net/expand/WebDeploymentTool

## IIS 5.1 on Windows XP Pro

If you have IIS 5.1, you'll need to add a wildcard mapping within IIS. This will make sure the URLs are captured by the aspnet_isapi.dll ISAPI filter. To add the mapping, you need to open the IIS control panel. Next right-click Default Website, and click the Configuration button. With the new window open, click the Add a New Mapping button. Set the extension .* and the executable to aspnet_isapi.dll, which is normally installed in C:\Windows\Microsoft.NET\Framework\v2.0.50727. Do not check the box “Verify that file exists,” since the URLs for MVC do not reference physical files.

## IIS 6.0 on Windows Server 2003 or XP Pro x64

You can do the same for IIS 6.0 by using a wildcard, but for a production environment, this will incur a performance hit. Essentially all requests, including image, CSS, and JavaScript files, are directed through the ASP.NET filter. A process was refined by Steve Sanderson to use Helicon's rewrite engine.3

Once you install this rewriter,4 you want to add a rewrite rule. This rule will add an .aspx extension to most requests so that the aspnet_isapi.dll will catch it. Here's a look at the rewrite rule:

```
Download BuildAndDeploy.html
1 # Add extensions to this rule to avoid them being processed by ASP.NET
2 RewriteRule ^(.*).(css|gif|png|jpeg|jpg|js|zip) $1.$2 [I,L]
3
```

- 3. http://blog.codeville.net/2008/07/04/options-for-deploying-aspnet-mvc-to-iis-6/

- 4. http://www.isapirewrite.com/
