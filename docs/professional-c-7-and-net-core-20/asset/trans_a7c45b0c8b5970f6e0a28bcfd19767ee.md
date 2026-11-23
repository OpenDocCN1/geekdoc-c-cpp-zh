
使用 dotnet 命令行的核心工具扩展，工具引用 Microsoft.EntityFrameworkCore.Tools.Dotnet（项目文件 MigrationsLib/MigrationsLib.csproj）：

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>netstandard2.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore"
      Version="2.2.0" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer"
      Version="2.2.0" />
  </ItemGroup>
  <ItemGroup>
    <DotNetCliToolReference
      Include="Microsoft.EntityFrameworkCore.Tools.Dotnet"
      Version="2.2.0" />
  </ItemGroup>
</Project>
```

要从 Web 应用程序使用上下文类，MenuContext 已实现使用依赖注入，构造函数需要 DbContextOptions（代码文件 MigrationsLib/MenuContext.cs）：

```csharp
public class MenuContext : DbContext
{
    public MenuContext(DbContextOptions<MenuContext> options)
        : base(options) { }
    public DbSet<Menu> Menu { get; set; }
    public DbSet<MenuCard> MenuCards { get; set; }
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);
        modelBuilder.HasDefaultSchema("mc");
        modelBuilder.ApplyConfiguration(new MenuCardConfiguration());
        modelBuilder.ApplyConfiguration(new MenuConfiguration());
    }
}
```

## 使用 ASP.NET Core MVC 托管应用程序

使用新的 ASP.NET Core MVC Web 应用程序时，使用 Microsoft.Extensions.DependencyInjection 的依赖注入已内置到模板中。要启用迁移，你只需使用扩展方法 AddDbContext 添加 EF Core DB 上下文，并使用 UseSqlServer 配置 SQL Server。数据库的连接字符串需要在配置文件中配置。这样一来，你就可以使用命令行进行迁移了（代码文件 MigrationsWebApp/Startup.cs）：

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddMvc();
    services.AddDbContext<MenuContext>(options =>
        options.UseSqlServer(
            Configuration.GetConnectionString("MenuConnection")));
}
```

> 注意 ASP.NET Core MVC 在第 31 章“ASP.NET Core MVC”中介绍。在此之前，你应该阅读第 20 章“依赖注入”和第 30 章“ASP.NET Core。”

## 托管 .NET Core 控制台应用程序

如果你的 EF Core DB 上下文未使用依赖注入，则可以直接使用已配置工具的上下文类。在这种情况下，连接字符串可以通过上下文的 `OnConfiguring` 方法获取。使用依赖注入时，连接字符串从外部注入。ASP.NET Core 从工具获得特殊支持，可访问 Web 应用程序的 `Main` 方法，通过依赖注入容器获取连接字符串。在控制台应用程序（UWP、WPF、Xamarin 应用程序除外）的 `Main` 方法中，你需要实现一个实现 `IDesignTimeDbContextFactory<TContext>` 接口的工厂类。当访问程序集时，.NET Core 工具会自动检测实现此接口的 `TContext` 类。此接口定义的 `CreateDbContext` 方法需要返回已配置的上下文（代码文件 `MigrationsConsoleApp/MenuContextFactory.cs`）：

```csharp
public class MenuContextFactory : IDesignTimeDbContextFactory<MenuContext>
{
    private const string ConnectionString =
        @"server=(localdb)\mssqllocaldb;database=ProCSharpMigrations;" +
        "Trusted_connection=true;";

    public MenuContext CreateDbContext(string[] args)
    {
        var optionBuilder = new DbContextOptionsBuilder<MenuContext>();
        optionBuilder.UseSqlServer(ConnectionString);
        return new MenuContext(optionBuilder.Options);
    }
}
```

.NET Core 工具使用的控制台应用程序项目文件需要引用 NuGet 包 Microsoft.EntityFrameworkCore.Design。Design 库仅供工具使用，不需要被调用应用引用，因此可以设置 `PrivateAssets` 属性（项目文件 `MigrationsConsoleApp/MigrationsConsoleApp.csproj`）：

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>netcoreapp2.0</TargetFramework>
    <PreserveCompilationContext>true</PreserveCompilationContext>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore" Version="2.0.0" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="2.0.0" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="2.0.0" PrivateAssets="All" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="..\MigrationsLib\MigrationsLib.csproj" />
  </ItemGroup>
</Project>
```

## 创建迁移

一切就绪后，你可以创建初始迁移。使用以下命令时，当前目录需要是库的目录——即定义工具引用的目录。以下命令创建名为 InitMenu 的初始迁移。使用选项 --startup-project 引用的启动项目包含包含服务器连接字符串的初始项目——要么是使用 ASP.NET Core Web 应用程序默认项目模板生成的 Main 方法，要么是前一节所示的实现 IDesignTimeDbContextFactory 的对象。

```
> dotnet ef migrations add InitMenu --startup-project .../MigrationsConsoleApp
```

如果你的项目包含多个 DB 上下文，则需要提供额外选项 --context 并提供 DB 上下文类的名称。

运行此命令会创建一个 Migrations 文件夹，其中包含基于模型创建完整数据库架构的快照（代码文件 MigrationsLib/Migration/MenuContextModelSnapshot.cs）：

```csharp
[DbContext(typeof(MenuContext))]
partial class MenuContextModelSnapshot : ModelSnapshot
{
    protected override void BuildModel(ModelBuilder modelBuilder)
    {
#pragma warning disable 612, 618
        modelBuilder
            .HasDefaultSchema("mc")
            .HasAnnotation("ProductVersion", "2.0.0-rtm-26452")
            .HasAnnotation("SqlServer:ValueGenerationStrategy",
                "SqlServerValueGenerationStrategy.IdentityColumn");

        modelBuilder.Entity("MigrationsLib.Menu", b =>
        {
            b.Property<int>("MenuId")
                .ValueGeneratedOnAdd();

            b.Property<int>("MenuCardId");

            b.Property<decimal>("Price")
                .HasColumnType("money");

            b.Property<string>("Text")
                .HasMaxLength(120);

            b.HasKey("MenuId");

            b.HasIndex("MenuCardId");

            b.ToTable("Menus");
        });

        modelBuilder.Entity("MigrationsLib.MenuCard", b =>
        {
            b.Property<int>("MenuCardId")
                .ValueGeneratedOnAdd();

            b.Property<DateTime>("LastUpdated");

            b.Property<string>("Title")
                .HasMaxLength(50);

            b.HasKey("MenuCardId");
            b.ToTable("MenuCards");
        });

        modelBuilder.Entity("MigrationsLib.Menu", b =>
        {
            b.HasOne("MigrationsLib.MenuCard", "MenuCard")
            .WithMany("Menus")
            .HasForeignKey("MenuCardId");
            .OnDelete(DeleteBehavior.Cascade);
        });

#pragma warning restore 612, 618
    }
}
```

对于每个迁移，都会创建一个从基类 Migration 派生的迁移类。此基类定义了 Up 和 Down 方法，允许将迁移应用到此迁移版本或回退一个级别（代码文件 MigrationsLib/versions_InitialMenus.cs）：

```csharp
public partial class InitialMenus : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.EnsureSchema(name: "mc");

        migrationBuilder.CreateTable(
            name: "MenuCards",
            schema: "mc",
            columns: table => new
            {
                MenuCardId = table.Column<int>(type: "int", nullable: false)
                    .Annotation("SqlServer:ValueGenerationStrategy",
                        SqlServerValueGenerationStrategy.IdentityColumn),
                IsDeleted = table.Column<bool>(type: "bit", nullable: false),
                LastUpdated = table.Column<DateTime>(type: "datetime2",
                    nullable: false),
                Title = table.Column<string>(type: "nvarchar(50)", maxlength: 50,
                    nullable: true)
            },
            constraints: table =>
            {
                table.PrimaryKey("PK_MenuCards", x => x.MenuCardId);
            });

        migrationBuilder.CreateTable(
            name: "Menus",
            schema: "mc",
            columns: table => new
            {
                MenuId = table.Column<int>(type: "int", nullable: false)
                    .Annotation("SqlServer:ValueGenerationStrategy",
                        SqlServerValueGenerationStrategy.IdentityColumn),
                MenuCardId = table.Column<int>(type: "int", nullable: false),
                Price = table.Column<decimal>(type: "money", nullable: false),
                Text = table.Column<string>(type: "nvarchar(120)", maxlength: 120,
                    nullable: true)
            },
            constraints: table =>
            {
                table.PrimaryKey("PK_Menus", x => x.MenuId);
                table.ForeignKey(
                    name: "FK_Menus_MenuCards_MenuCardId",
                    column: x => x.MenuCardId,
                    principalSchema: "mc",
```
