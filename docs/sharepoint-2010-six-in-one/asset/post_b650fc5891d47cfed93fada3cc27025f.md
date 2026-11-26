
- SharePoint Server 2010 Standard Edition: In addition to the functionality available in Foundation, SharePoint Server Standard also supports the creation of Profile pages and the ability to search your external data sources. The Secure Store Service is also available with this edition.

- SharePoint Server 2010 Enterprise Edition: In addition to the functionality available in SharePoint Server Standard, the Enterprise edition also supports the Business Data Web Parts and deeper integration with Office clients.

## SUMMARY

This chapter introduced Business Connectivity Services and the various components that can make up a BCS solution. It discussed how the BCS fits with the Composites strategy and what some of the potential solution types are that can be built with BCS.

Armed with the understanding of what the various components of BCS are and in general how they are used, Chapter 11 walks through scenarios that show how to use the key components in various BCS solution types.

## Building Solutions Using Business Connectivity Services

## WHAT'S IN THIS CHAPTER?

- Learn how to assemble out-of-the-box BCS building blocks into solutions
- Review steps to build External Content Types (ECT) using SharePoint Designer 2010 and Visual Studio 2010
- Understand how to extend Office using external data and BCS

In Chapter 10 you were introduced to Business Connectivity Services (BCS) and the types of solutions that can be built using BCS. This chapter walks you through several scenarios to show how you can build solutions using BCS. A detailed walk-through of each solution is beyond the scope of this book; however, this chapter should provide you with the guidance you need to decide which methods might be appropriate for your business needs.

## BCS BUILDING BLOCKS: DEEP DIVE

The first solutions explored here leverage some of the out-of-the-box building blocks discussed in the previous chapter. For simplicity the walk-throughs in this section assume any entities used already exist in the environment — you explore creating entities later in this chapter.

## Walk-Through: Using External Lists

Once an External Content Type exists, one of the most common next steps is to create an external list using the ECT. You have several ways to create an external list, but this walk-through uses only the browser. To get started, browse to a site where you have designer or full-control permissions. From the Site Actions menu, select More Options to bring up the Create dialog. To make it easier to find, you may want to select the List option to filter by, as shown in Figure 11-1. Select External List from the installed items window and click Create.

![](img/39df14430831d855c0b5afca90612649_315_0.png)

### FIGURE 11-1

The next screen allows you to configure your external list. Figure 11-2 shows the sample configuration values. In addition to Name and Description (common fields when creating a traditional list), you also can specify a data source (an External Content Type). The External Content Type Picker control allows you to view a list of all installed ECTs and choose the appropriate data source.

![](img/39df14430831d855c0b5afca90612649_315_1.png)

### FIGURE 11-2

After clicking Create, your external list is created and displayed using the default view as shown in Figure 11-3. A few clicks will show you that the external list acts very much like a traditional list. You can sort by each of the columns, apply filters, and navigate to individual items just as you would with a traditional list.

![](img/39df14430831d855c0b5afca90612649_316_0.png)

One piece of functionality you might expect to have is the ability to change column names and their order. In a traditional list this would be configurable on the List Settings screen. Note that for an external list the column names, types, and order appear fixed as shown in Figure 11-4. To change any of those options you need to modify the related External Content Type (specifically the Read List and Read Item operations). Creating operations is discussed in detail later in this chapter.

| Columns | Type | Required |
| :--- | :--- | :--- |
| TerritoryID | Integer | ✓ |
| Name | Single line of text | ✓ |
| CountryRegionCode | Single line of text | ✓ |
| Group | Single line of text | ✓ |
| SalesYTD | Decimal | ✓ |
| SalesLastYear | Decimal | ✓ |
| CostLastYear | Decimal | ✓ |
| Rowguid | Decimal | ✓ |
| ModifiedDate | Date and Time | ✓ |

One important piece of functionality you do get with an external list is the ability to define new views. On the List Tools section and List tab of the Ribbon, select Create View. Just as with a traditional list, you can select a view format or choose to start from an existing view. For this example, choose to start with the SalesTerritory Read List view. You will need to give your view a name (United States in this example), and then you'll have the ability to select columns and their order. Uncheck CountryRegionCode and Group as shown in Figure 11-5.

![](img/39df14430831d855c0b5afca90612649_317_0.png)

### FIGURE 11-5

Next you can define a filter to ensure that only sales territories from the United States appear. To do this, select CountryRegionCode, select “is equal to,” and type the value “US” as shown in Figure 11-6.

![](img/39df14430831d855c0b5afca90612649_317_1.png)

### FIGURE 11-6

Click OK to save your view and your new, filtered view will be displayed. Views are an easy way to create powerful data visualizations through filtering, sorting, and grouping.

## Walk-Through: Using BCS Data Columns

Another very useful feature of External Content Types is the ability to add a field from an ECT to a traditional list or library. In this example, you add a sales territory to a standard document library. Browse to the Shared Documents library, and when you are on the default view for the document library, select Library Settings from the Library tab in the Library Tools section of the Ribbon. This will bring up the Library Settings screen. Scroll down to the Columns section (shown in Figure 11-7) and select Create Column.

### Columns

A column stores information about each document in the document library. The following columns are currently available in this document library:

| Column (click to edit) | Type | Required |
| :--- | :--- | :--- |
| Title | Single line of text | |
| Created By | Person or Group | |
| Modified By | Person or Group | |
| Checked Out To | Person or Group | |

- Create column
- Add columns from site columns
- Column indexing
- Indexed columns

### FIGURE 11-7

On the Create Column screen you can choose what kind of column you want to create. To add a BCS data column, select External Data for the type. Once you have selected External Data, a new configuration section will display with an External Content Type picker. Once you have selected the Sales Territory ECT, the list of fields to be shown will be populated. From this, Name should be selected as shown in Figure 11-8.

![](img/39df14430831d855c0b5afca90612649_318_0.png)

### FIGURE 11-8

SharePoint 2010 supports a new feature when using External Data or Lookup fields; this is the ability to display additional fields alongside lookup values. In this scenario, CountryRegionCode and Group are also selected, so those fields will also show up in your views alongside the BCS data column. Click OK to save the change to the document library, and then browse back to the Shared Documents library. Your fields will already display, but any existing content will not have a value to display. Click a sample document and choose to edit the properties. On the edit form your new column will be displayed as an External Data Picker control. Select a sales territory and save your changes. When you return to the default view, you should see data displayed in the three new columns shown in Figure 11-9.

![](img/39df14430831d855c0b5afca90612649_319_0.png)

### FIGURE 11-9

You can now add powerful metadata from external systems to your SharePoint lists and libraries. Later in this chapter you'll explore how to surface BCS data columns inside your document content as updatable External Data Picker controls.

## Walk-Through: Using BCS Web Parts

Next you explore how to use the out-of-the-box Business Data Web Parts to create an interactive dashboard page. The first thing you need to do is create your dashboard page. To create the page, select Create Page from the Site Actions menu and then enter a page name (we'll use "Dashboard") when prompted. Before creating any content it's a good idea to determine the layout of the page you want to use. For this example, select Two Columns from the Text Layout drop-down on the Format Text Ribbon as shown in Figure 11-10.

![](img/39df14430831d855c0b5afca90612649_319_1.png)

### FIGURE 11-10

Now that your dashboard page exists, you can add Business Data Web Parts to it. Click the table cell on the left and select the Insert tab from the Editing Tools section of the Ribbon. Choose Web Part and then browse to the Business Data category. Choose to add a Business Data list and click Add.

Now that the Web Part has been added, you are given a link to open the tool pane and configure the Web Part. Click the link and open the tool pane. From the Business Data List tool pane, configure the Web Part to display the Sales.
