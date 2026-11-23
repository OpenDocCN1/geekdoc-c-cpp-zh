```
principalTable: "MenuCards",
                principalColumn: "MenuCardId",
                onDelete: ReferentialAction.Cascade);
            });

        migrationBuilder.CreateIndex(
            name: "IX_Menu_MenuCardId",
            table: "Menus",
            schema: "mc",
            column: "MenuCardId");
        }

        protected override void Down(MigrationBuilder migrationBuilder)
        {
            migrationBuilder.DropTable(
                name: "Menus",
                schema: "mc");

            migrationBuilder.DropTable(
                name: "MenuCards",
                schema: "mc");
        }
```

After making a change to a model, such as adding Allergens to the Menu class (code file MigrationsLib/Menu.cs):

```
public class Menu
    {
        public int MenuId { get; set; }
        public string Title { get; set; }
        public decimal Price { get; set; }
        public string Allergens { get; set; }
        public List<MenuCard> MenuCards { get; set; }
        public MenuCard MenuCard { get; set; }
        public override string ToString() => Title;
    }
```

# Requires a new migration:

> > dotnet ef migrations add AddAllergens --startup-project ..\MigrationsConsoleApp

With the new migration, that snapshot class is updated to show the current state, and a new Migration type is added to add and remove the allergen column with the Up and Down methods (code file MigrationsLib/<version>_AddAllergens.cs)

```
public partial class AddAllergens : Migration
    {
        protected override void Up(MigrationBuilder migrationBuilder)
        {
            migrationBuilder.AddColumn<string>(
                name: "Allergens",
                schema: "mc",
                table: "Menus",
                type: "nvarchar(max)",
                nullable: true);
        }

        protected override void Down(MigrationBuilder migrationBuilder)
        {
            migrationBuilder.DropColumn(
                name: "Allergens",
                schema: "mc",
                table: "Menus");
        }
    }
```