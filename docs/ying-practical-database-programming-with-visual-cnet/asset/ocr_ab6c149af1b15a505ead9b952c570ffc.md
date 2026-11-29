Course page to the client. Therefore, the Page_Load() method of the Course page will be triggered and run again as a refreshed Course page is sent back. The result of execution of this Page_Load() method is to attach another copy of all faculty members to the end of those faculty members that have been already added into the combobox control ComboName when the Course page is displayed in the first time. As the number of the faculty item clicked on from the CourseList box increases, the number of copies of all faculty members will also increase and be displayed the ComboName box. To avoid this duplication, we only need to add all faculty members the first time as the Course page is displayed, but do nothing if any another AutoPostBack property occurs.

The coding for the Back button's click method is similar to that for the Back button in the Faculty page. When this button is clicked on by the user, the Course page should be switched back to the Selection page. The Redirect() method of the server Response object is used to fulfill this switching back function. Double-click on the Back button from the Course page window and enter the following codes into this method:

```
Response.Redirect("Selection.aspx");
```

Let's continue with the coding for the Select button's click method.

# 8.3.9.2 Coding for Select Button Click Method

As we mentioned at the beginning of this section, the function of this method is: When the user selects the desired faculty member from the Faculty Name combobox control and clicks on the Select button, all course_id related to courses taught by the selected faculty should be retrieved from the database and displayed in the listbox control ListRows on the Course page.

Double-click on the Select button from the Course page window to open its Click method, and enter the codes shown in Figure 8.26 into this method.

Let's take a look at this piece of code to see how it works.

![](bbox=[0.203, 0.63, 0.906, 0.922])

Figure 8.26 Coding for the Select button's click method.