We can also improve the security of this command by retrieving the connection string from .NET secrets instead of using an open text value. To do so, we will first need to add a secret entry by executing the following command:

```
dotnet user-secrets set ConnectionStrings:Default "Server=(localdb)\\mssqllocaldb;Database=DatabaseFactoryManager;Trusted_Connection=True;MultipleActiveResultSets=true"
```

And then, we can modify our original command by referencing the key of the secret rather than the actual value:

```
dotnet ef dbcontext scaffold Name=ConnectionStrings:Default Microsoft.EntityFrameworkCore.SqlServer --schema dbo
```

Now, we can create another Web application project, add the necessary NuGet packages to it and run either of the preceding commands inside the project folder.

# Looking at auto-generated code

Once we run these commands inside a new project folder, we should expect all the entity objects to be present in it, along with the database context, as demonstrated by figure 5.7:

![](bbox=[0.35, 0.485, 0.65, 0.665])

Figure 5.7: Auto-generated code inside a project folder