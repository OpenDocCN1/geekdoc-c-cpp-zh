# # Introduction to Creating a Report from Two or More SharePoint Lists

In this section, we create a report from two or more SharePoint lists.

# ## Adding a Second List and Making It Available as a Table

In this hour, we create a report from two SharePoint lists that share a common field. To do this—for reasons explained in Hour 19, “Producing a Report from a Single SPF 2010 List,”—we use Access 2010.

We already have the CompanyStaffNumbers List stored as a table in BookDatabase19, so the initial task in this section is to first create a second SharePoint list and then use the same technique as that for first list to move it to BookDatabase19.

Again the technique is to create a new Custom List as we have done before. This time the Custom List will be called CompanyAddresses and will have columns, as shown in Figure 20.1. Again remove the title field from the All Items view.

| Columns (Add to list) | Type | Required |
| :--- | :--- | :--- |
| Title | Single line of text | ✓ |
| First Name | Single line of text | |
| Last Name | Single line of text | ✓ |
| Address | Single line of text | |
| City | Single line of text | |
| Zip | Single line of text | |
| SPF | Single line of text | |
| Company | Single line of text | |
| Web Page | Hyperlink or Picture | |
| Created By | Person or Group | |
| Modified By | Person or Group | |

For this to make sense when used in connection with the existing list, you need to add a single item each for HP, IBM, and Oracle giving their company details. I’ll also add the same information for Microsoft because I expect to add information for Microsoft to the CompanyStaffNumbers list some time.

Figure 20.2 displays the added data.

| Company | Address | City | State | ZIP | Country | Web Page |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| HP | 3000 Hanover St. | Palo Alto | CA | 94304 | USA | http://www.hp.com |
| IBM | 1 New Orchard Road | Armonk | NY | 10504-1783 | USA | http://www.ibm.com |
| Microsoft | One Microsoft Way | Redmond | WA | 98052-6399 | USA | http://www.microsoft.com |
| Oracle | 500 Oracle Parkway | Redwood Shores | CA | 94065 | USA | http://www.oracle.com |

> > The List selection screen (in Hour 18, “Sharing Access 2010 Tables with SPF 2010,” Figure 18.15, where it is for a different site, so there are different Lists)