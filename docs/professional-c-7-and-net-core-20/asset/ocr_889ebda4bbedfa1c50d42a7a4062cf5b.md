```
b.ToTable("MenuCards");

});

modelBuilder.Entity("MigrationsLib.Menu", b =>
{
    b.HasOne("MigrationsLib.MenuCard", "MenuCard")
    .WithMany("Menus")
    .HasForeignKey("MenuCardId");
    .OnDelete(DeleteBehavior.Cascade);
    .OnDelete(DeleteBehavior.Cascade);
});

#pragma warning restore 612, 618
}
```

For every migration, a migration class deriving from the base class Migration is created. This base class defines the Up and Down methods that allow applying the migration to this migration version or step a level back (code file MigrationsLib/versions_InitialMenus.cs):

```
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