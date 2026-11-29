# ## 2.1 Sources of Data

Before you can analyze your data, before you can run a report, before you can do anything with your data, SAS Enterprise Guide must be able to read your data. Your data might be in a data warehouse on a mainframe, or on a piece of paper sitting on your desk. Whatever form your data take, there is a way to get your data into SAS Enterprise Guide.

**New SAS data tables** If you have a small amount of data, or if you’ve collected the data yourself, then you may find the easiest way to get your data into SAS Enterprise Guide is to type them directly into a Data Grid. To do this, just open an empty Data Grid like the one below, set the properties for the columns, and enter your data. SAS Enterprise Guide makes a SAS data table (also called a SAS data set) from the data you type into a Data Grid. Sections 2.4 to 2.6 describe Data Grids in more detail.

|   | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| 1 |  |  |  |  |  |  |
| 2 |  |  |  |  |  |  |
| 3 |  |  |  |  |  |  |
| 4 |  |  |  |  |  |  |
| 5 |  |  |  |  |  |  |
| 6 |  |  |  |  |  |  |
| 7 |  |  |  |  |  |  |
| 8 |  |  |  |  |  |  |
| 9 |  |  |  |  |  |  |
| 10 |  |  |  |  |  |  |
| 11 |  |  |  |  |  |  |
| 12 |  |  |  |  |  |  |

**Existing SAS data tables** You may have SAS data tables that were created in SAS or in another project in SAS Enterprise Guide. To open a SAS data table in SAS Enterprise Guide, select **File ▶ Open ▶ Data** from the menu bar. In the Open Data window, navigate to the location of the SAS data table. Once you have found the data table you want, click **Open**. SAS Enterprise Guide will immediately add the SAS data table to your project and display it in a Data Grid.

| Volcano | Depths | Days | Price | Difficulty |
|---|---|---|---|---|
| Etna | Catania | 7 | $1,075 | m |
| Fuji | Tokyo | 2 | $225 | c |
| Kenya | Nairobi | 6 | $830 | m |
| Kilauea | Hilo | 1 | $95 | e |
| Kilimanjaro | Nairobi | 9 | $1,310 | c |
| Krakatau | Jakarta | 7 | $895 | e |
| Pelee | San Jose | 1 | $95 | e |
| Reventador | Quito | 4 | $575 | m |
| St. Helens | Portland | 2 | $167 | e |
| Vesuvius | Rome | 6 | $985 | e |

**Raw data files** Raw data files are files that contain no special formatting. They are sometimes called text, ASCII, sequential, or flat files and can be viewed using a simple text editor, such as Microsoft Notepad. SAS data tables and Microsoft Excel files are not raw data files. If you open a spreadsheet or SAS data table in Microsoft Notepad, you’ll see lots of strange characters that Microsoft Notepad simply can’t interpret.