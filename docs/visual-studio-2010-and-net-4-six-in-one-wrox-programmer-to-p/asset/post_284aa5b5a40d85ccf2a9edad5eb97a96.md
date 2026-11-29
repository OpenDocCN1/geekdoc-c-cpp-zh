
## LISTING 17-1: Code for the Combined-Page Mode in the Global.asax File

```
public static void RegisterRoutes(RouteCollection routes)
{
    DefaultModel.RegisterContext(typeof(RetroGamesDataContext),
        new ContextConfiguration() { ScaffoldAllTables =
            true });
    // Original URL routing
    //routes.Add(new DynamicDataRoute("*{table}/{action}.aspx") {
    // Constraints = new RouteValueDictionary(new { action =
    // "List|Details|Edit|Insert" }),
    // Model = DefaultModel
    //});

    // Customized URL routing
    routes.Add(new DynamicDataRoute("*{action}/{table}.aspx")
    //({
    // Constraints = new RouteValueDictionary(new { action =
    // "List|Details|Edit|Insert" }),
    // Model = DefaultModel
    //});

    // Combined-page mode
    routes.Add(new DynamicDataRoute("{table}/ListDetails.aspx")
    {
    Action = PageAction.List,
    ViewName = "ListDetails",
    Model = DefaultModel
    });

    routes.Add(new DynamicDataRoute("{table}/ListDetails.aspx")
    {
    Action = PageAction.Details,
    ViewName = "ListDetails",
    Model = DefaultModel
    });
}
```

Code file [RetroGamesWeb/Global.asax] available for download at Wrox.com

After making the aforementioned changes, all the operations work on the same URL,
http://localhost:2952/RetroGamesWeb/Games/ListDetails.aspx.

Notice that ListDetails is the combination of List and Details. The template page is different than
the List template used in the previous cases.

## Performing CRUD Operations on the Same Page

The behavior of the Dynamic Data website will be slightly different because all the CRUD
operations are going to run on the same page. Thus, a new selection mechanism is available to
choose the active record, and different buttons provide access to the different operations.

Follow these steps to display data from the Game table and test the new behavior of the Dynamic Data website:

- 1. Display the Default.aspx page in your default web browser.
- 2. Click the hyperlink for the desired table listed under “My tables” (Games for the Game table). Now, the web browser displays the page that will allow you to perform all the operations, including listing the data from the selected table, http://localhost:2952/RetroGamesWeb/Games/ListDetails.aspx. The first row appears with a yellow background, the selected record, and the detailed view for this selected record will appear at the bottom of the page. It will provide buttons on the left with three operations for each record — Edit, Delete, and Select. There is no need to show a Details button, because the detailed view is already visible for the selected record. Also, three buttons will appear at the bottom of the detailed view for the selected record — Edit, Delete, and New — as shown in Figure 17-12.

| | Name | ReleaseDate |
|---|---|---|
| Edit Delete Select | DONKEY KONG | 11/21/1983 12:00:00 AM |
| Edit Delete Select | GALAGA '84 | 1/1/1984 12:00:00 AM |
| Edit Delete Select | INVADERS | 1/1/1982 12:00:00 AM |
| Edit Delete Select | WONDERBOY | 12/23/1982 12:00:00 AM |

FIGURE 17-12: Detailed view with three buttons

- 3. Click the Select button for a different row. The corresponding record appears with a yellow background and its detailed view will appear at the bottom of the page. It works by calling a JavaScript postback for the GridView control that is displaying the data from the table:

```
javascript:__doPostBack('ctl00$ContentPlaceHolder1$GridView1','Select$1')
```

- 4. Click the Edit button at the left of one of the rows. The grid will enable an in-place editing of the record and will provide Update and Cancel buttons, as shown in Figure 17-13.

| | Name | ReleaseDate |
|---|---|---|
| Edit Delete Select | DONKEY KONG | 11/21/1983 12:00:00 AM |
| Update Cancel | GALAGA '84 NEW EDIT | 1/1/1984 12:00:00 AM |

FIGURE 17-13: Update and Cancel buttons

- 5. Click the Edit button at the bottom of the page. This button enables the capability to update each field using the detailed view instead of the aforementioned in-place editing, as shown in Figure 17-14.

| | |
|---|---|
| Edit Delete Select | GALAGA '84 |
| Edit Delete Select | INVADERS |
| Edit Delete Select | WONDERBOY |

| Name | GALAGA '84 NEW EDIT |
| ReleaseDate | 1/1/1984 12:00:00 AM |
| Update Cancel | |

FIGURE 17-14: Updating fields through the detailed view

> By commenting and uncommenting a few lines of code, you can provide in-line editing capabilities and perform all the operations in a single page working with the combined-page mode. You can select the desired Dynamic Data's URL routing according to the applications' requirements.

## Creating a Dynamic Data Application for Master-Detail Relationships

So far, you have learned about the basics for Dynamic Data with a single table. Before diving deeper into Dynamic Data's templates structure, let's move to a more complex data model, with many tables and different kinds of relationships between them.

Figure 17-15 shows the structure of the following new tables related to the Game table:

- GameCategory
- Gender
- Player
- PlayerScore

Also, the Game table has a new Boolean field, Played, and a GameCategoryId that represents a many-to-one relationship with GameCategory.

![](img/82380937858cf194794c233587bd3c1e_766_0.png)

FIGURE 17-15: Structure of new tables

Each game must have a category. Each time a game is played by a player, the score is saved in the PlayerScore table. Each player must have a gender (male or female, defined in the Gender table).

The five tables are part of a new version of the RetroGames SQL Server 2008 database. You can create a new database with a similar structure to run this example. The goal is to use a data model with many kinds of relationships in an ASP.NET Dynamic Data website.

Follow the previously described steps to create a new ASP.NET Dynamic Data LINQ to SQL website with the new data model. Use RetroGamesWeb2 as the solution name. Remember to add the data model and to register the data context. The O/R Designer's left panel will display the five entities and their relationships, as shown in Figure 17-16.

![](img/82380937858cf194794c233587bd3c1e_767_0.png)

FIGURE 17-16: Entities and their relationships

## Filtering Data from Many Related Tables

As happened with the previous database, you just made very small changes to the code provided by the template. However, in this case, there are many complex relationships that the Dynamic Data must decode to provide really useful CRUD operations and scaffolding behavior.

Follow these steps to display data from the different related tables and test the default filters offered by a more complex Dynamic Data website:

- 1. Display the Default.aspx page in your default web browser. It will display a page with the list of tables available in the data model — in this case, the five tables, as shown in Figure 17-17.
- 2. Now, click the Games hyperlink under “My tables” (Games for the Game table). The web browser will display the Games/list.aspx page with the data from the selected table. In this case, it also shows the Name for the GameCategory and a “View PlayerScores” button for each row. Because the Played field is of the Boolean type (bit type in SQL Server), it uses a checkbox to display its value. Also, it displays two filter combo boxes, Played and GameCategory, as shown in Figure 17-18.

## My tables

| Table Name |
| :--- |
| GameCategories |
| Games |
| Genders |
| Players |
| PlayerScores |

FIGURE 17-17: List of tables

### Games

| Played | All ▼ |
| GameCategory | All ▼ |

| | Name | ReleaseDate | Played | PlayerScores | GameCategory |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Edit Delete Details | INVADERS | 1/1/1982 12:00:00 AM | ☐ | View PlayerScores | Space |
| Edit Delete Details | WONDERBOY | 12/23/1982 12:00:00 AM | ☐ | View PlayerScores | Arcade |
| Edit Delete Details | DONKEY KONG | 11/21/1983 12:00:00 AM | ☐ | View PlayerScores | Arcade |
| Edit Delete Details | GALAGA '84 | 1/1/1984 12:00:00 AM | ☐ | View PlayerScores | Space |

- * Insert new item

FIGURE 17-18: Page with data from a selected table

> The default behavior of Dynamic Data is to add filters to Boolean fields, enumerations, and each foreign key. However, you can also customize the default templates to add more filters.

- 3. Select a GameCategory in the corresponding combo box at the top of the grid, and the grid will be updated to display the games that correspond to the selected category. You can also
