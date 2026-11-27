![](bbox=[0.112, 0.086, 0.895, 0.326])

# FIGURE 12.4 Tree Dialog window showing the Tree View control with its initial directory label values: (a) root DiagramEng Blocks directory, (b) block groups, and (c) specific available blocks.

# TABLE 12.4 Bitmap Properties and Settings for the Four (Combined) Bitmap Images for the Tree View Control

| Object | Property | Setting | Icon |
| :--- | :--- | :--- | :--- |
| Bitmap | ID: | IDB_BITMAP_TREE | [Icon] |
| | File name: | res\\bitmap_tbmp | |
| | Width: | 64 | |
| | Height: | 16 | |
| | Colors: | 16 | |

3. Draw four icons side by side in the editor area: (1) a closed folder, (2) a shaded folder, (3) an unchecked check box, and (4) a checked check box, as shown in Figure 12.5. Use the 16 x 16 pixel icons provided in the IDR_MAINFRAME toolbar resource as a drawing guide, being careful to stay within the 16 x 16 pixel limit for each icon.

4. Add a private member variable to the CTreeDialog class of type CImageList with name "m_TreeImageList".

![](bbox=[0.185, 0.705, 0.815, 0.888])

# FIGURE 12.5 Sample icons for the node leaves of the Tree View control shown in the editor area: each icon is of size 16 x 16 pixels; hence, the total width of the bitmap property is 64 pixels (as shown in Table 12.4).