This second scenario is a once-only copy of a List from SharePoint to Access 2010.
If we, for instance, want to create a report from a List (see Hour 19), we might want this report irregularly; in such a case there would be no good reason for having a permanent link between the List and an Access 2010 table. So we would copy the list across, use it (in Access 2010) to create the report, and then delete the Access 2010 table. In a few months' time we might want a new report using new data, so we would then copy the list to Access 2010 again. The import steps are not many, but not needing to do them again after saving them with Figure 18.9 can cut down on the time this would take.

> This sounds logical, but you still need to create the report in the second scenario. If you have a linked table, you can create the report once, save it, and reuse it again, and it always uses the latest data. My tip therefore is to use this transfer method only for genuine one-off actions.

The database and table combination created as a result of following the preceding instructions differs from Figure 18.6 in two respects:

+   - It contains the contents of a different List.
+   - Although you can add new items to the table (and edit or delete), these changes will never be visible in the original List.

# Scenario 3: Exporting an Access 2010 Table to Become a SharePoint List (One-Off)

The previous two scenarios of the interaction between SPF 2010 and Access 2010 both originated at the SPF 2010 end. The following three scenarios originate at the Access 2010 end.

The first of them is roughly the opposite of Scenario 2. To start this scenario we need an Access 2010 table. The table created in Scenario 2 is suitable for our use because it is already in existence and it is not linked in any way to SPF 2010. To make quite sure of that, add a few additional contacts and make sure that they do not appear in the equivalent List in SPF1. They don't, so we can use this completely separate table (see Figure 18.10).

Do the following steps:

+   1. Select External Data.