![](bbox=[0.106, 0.103, 0.59, 0.363])

# Figure 7.10 Updated faculty record.

To validate this updating, make sure that the faculty name of the updated record is in the ComboName combobox and then click on the Select button to retrieve that updated record. You can see that the faculty record is indeed updated, as shown in Figure 7.10.

To delete this faculty record, click on the Delete button with either the TableAdapter or DBDirect or the TableAdapter.Update method as you like. A MessageBox is displayed to ask you to confirm this deletion. Click on Yes if you want to delete it. Then you can validate that deletion by clicking on the Select button to try to retrieve that deleted record. What happened after you clicked on the Select button? A message “No matched faculty found” is displayed to indicate that the faculty record has been deleted from the database.

Note that when you update the faculty name by changing the content of the Faculty Name textbox, you go to the ComboName combobox to select the modified faculty name from that box to perform the data validation by clicking on the Select button after you finished updating that record. You need to perform the same operations if you want to delete that record from the database. The key is that the content of the Faculty Name textbox may differ from the content of the Faculty Name combobox ComboName, and the former is an updated faculty name and the latter is an old faculty name of the faculty name is performed.

Our project is very successful!

In order to keep our sample database neat and complete, it is highly recommended to recover those deleted faculty records in the Faculty table and courses related to the deleted faculty member in the Course table to our sample database CSE_DEPT. You can perform recovering the deleted faculty member in either way:

+   1. Open our sample database CSE_DEPT.accdb to recover the deleted faculty record.

+   2. Use the Insert Faculty Form window to do that recovery.

When using the second method to do this recovery, enter the following information to the associated textbox in the Insert Faculty Form window to recover the deleted faculty member, Ying Bai: