Description field. It's impossible to populate the Links list in bulk from, say, an Excel spreadsheet containing a URL column and a Description column.

The way around this is to add an additional column, perhaps called Site Description, and use this in the Datasheet view along with the URL column. In this way, you can bulk populate a Links list.

If you do this, all you will have is a URL field containing a URL (unless you copy the cells from a Datasheet View of another SharePoint Links list, in which case the URL columns you copy transfer both the URL and the Description). In other words, there's no corresponding description. In such cases, Figure 9.1 displays where only the URL field has a value; the description field is empty.

![](bbox=[0.22, 0.35, 0.68, 0.62])

FIGURE 9.1 Editing a single Links list item

Figure 9.1 is what you see when adding an item to a links list of the type previously described with three additional columns/fields. When adding an item to a standard links list, the three rows in Figure 9.1 starting with “Issue Date” would not be visible.

After a bulk populate, it's usually necessary to edit each item individually because then the Description field is available. In such a situation, it would be possible to copy the contents of the Site Description field into the second box in the URL section. It might not be the fastest process overall, but it’s not that demanding. If you don’t do this, the description will be assumed to be the same as the contents of the URL field, and that URL will be what you see in views of the list. So this tidying up process is important because most users want to see the description (in this case of a Knowledge Base article) and not a less meaningful URL.