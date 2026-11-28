want to exclude special files like source control—in this case Subversion—by adding the **\*.svn\*** to the Exclude attribute. This is referenced as @(WebFiles) in the copy command. Note the use of %25(RecursiveDir) to the Copy task. This lets the Copy task know that you want to preserve the directory structure from the source it is copied from. We then use the WebDirectoryCreate task to build a virtual directory.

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