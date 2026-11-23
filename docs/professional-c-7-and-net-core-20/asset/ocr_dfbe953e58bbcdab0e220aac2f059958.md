```
services.AddDbContext<MenuCardsContext>(options =>
options.UseSqlServer(
Configuration.GetConnectionString("*DefaultConnection*")));
}
//...
```

With the configuration file, the DefaultConnection connection string references the local SQL Server instance that comes with Visual Studio 2017. Of course, you can change this and also add a connection string to SQL Azure (code file MenuPlanner/appsettings.json):

```
{
"ConnectionStrings": {
"DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=MenuPlanner;
Trusted_Connection=True;MultipleActiveResultSets=true"
},
}
//...
```

# Creating a Database

You can use EF Core commands to create the code to create the database. With a command-line prompt, you use the .NET Core Command Line (CLI) with the ef command to create code to create the database automatically. Using the command prompt, you must set the current folder to the directory where the project file is located:

```
.dotnet ef migrations add InitMenuCards --context MenuCardsContext
```

> NOTE The dotnet ef tool extensions are discussed in Chapter 26.

Because multiple data contexts (the MenuCardsContext and the ApplicationDbContext) are defined with the project, you need to specify the data context with the --context option. The ef command creates a Migrations folder within the project structure and the InitMenuCards class with an Up method to create the database tables, and the Down method to delete the changes again (code file MenuPlanner/Migrations/ [date]InitMenuCards.cs):

```
public partial class InitMenuCards : Migration
{
public override void Up(MigrationBuilder migrationBuilder)
{
migrationBuilder.CreateTable(
name: "MenuCards",
columns: table => new
{
Id = table.Column<int>(nullable: false)
.Annotation("SqlServer:ValueGenerationStrategy",
SqlServerValueGenerationStrategy.IdentityColumn),
Active = table.Column<bool>(nullable: false),
Name = table.Column<string>(maxLength: 50, nullable: true),
Order = table.Column<int>(nullable: false)
},
constraints: table =>
{
table.PrimaryKey("PK_MenuCards", x => x.Id);
});
}
```