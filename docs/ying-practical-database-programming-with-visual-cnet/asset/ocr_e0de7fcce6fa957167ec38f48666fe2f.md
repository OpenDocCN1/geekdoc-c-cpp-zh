Open the Visual Studio.NET, go to the File/Open Web Site menu item, and browse to our folder Chapter 8. Then select our new project OracleWebInsert and click on the Open button to open it. First, let's complete our graphic user interface design by adding two controls to the Faculty page.

# 8.8.1 Add Two Controls to Faculty Page

Open the Faculty Form window and add the two controls shown in Table 8.12 into this Faculty page. Your modified Faculty page should match the one shown in Figure 8.65.

Table 8.12 Added Controls to Faculty Web Page

| Type | ID | Text | TabIndex | BackColor | Font |
|---|---|---|---|---|---|
| Label | lbl1 | Faculty Photo | 0 | | Bold/Smaller |
| TextBox | txtPhoto | | 1 | | |

Next let's perform some code modifications to some methods in the Faculty page.

# 8.8.2 Modify Codes to Some Methods on Faculty Page

+   1. First, we need to remove some codes from the Page_Load() method and add some new codes to retrieve the updated faculty members from our sample database to confirm the data insertion action.

![](bbox=[0.1, 0.55, 0.59, 0.91])

Figure 8.65 Modified Faculty page.