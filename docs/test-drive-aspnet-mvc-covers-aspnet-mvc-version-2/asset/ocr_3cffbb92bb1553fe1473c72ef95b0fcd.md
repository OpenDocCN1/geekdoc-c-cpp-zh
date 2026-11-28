# Using the Migrator.NET Task

Migrator has an MSBuild task to do the migration for us. So, let's create a new target in our build file to upgrade the database to the latest version:

```
<UsingTask AssemblyFile="lib\Migrator.MSBuild.dll"
TaskName="Migrator.MSBuild.Migrate" />
...omit other targets...
<Target Name="Migrate" DependsOnTargets="Compile">
    <Migrate Provider="SqlServer"
        Connectionstring="Database=GetOrganized;Data Source=localhost;
        User Id=User;Password=password;"
        Migrations="GetOrganized\bin\GetOrganized.dll"/>
</Target>
```

To include other MSBuild files in your build, use the UsingTask element. On line 2, we include the Migrator .NET DLL in the lib directory. This enables the migrate task, which we then use on line 7. The task takes a Connectionstring to the database as one of its attributes. Also, you need to specify a Provider for the database type. Finally, you need to provide the assembly that the migrations are in by using the Migrations attribute.

Executing this target will upgrade your database to the latest version. With the most current database ready, we can now run our persistence and unit tests against it.

# Adding Unit Tests to the Build

Making tests part of the build is an important step for continuous integration. It's also makes it easier to run the full suite of tests before checking your code in. Since MSBuild does not have a task for running NUnit tests, we need to get that from somewhere else.

As we saw in the previous section, we can extend MSBuild with custom tasks. Tigris, an open source consortium, provides an MSBuild project extension with more than 85 useful tasks, one of which is an NUnit task. To use it in our build file, you'll need to download the MSBuild tasks from Tigris.2 There are two files that need to be added to the lib folder in your solution, the MSBuild.Community.Tasks.dll and the

2. http://msbuildtasks.tigris.org/