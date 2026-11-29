# 9.12.7.2 Implement and Test Web Service Project

Click on the Start Debugging button to run the project. First, let's test the Web method OracleUpdateSP() to update a course record CSE-665 that is taught by the faculty member Ying Bai against our sample database. To do that, let's first check the original detailed information of this course by running the Web method GetOracleCourseDetail() by clicking on it from the opened built-in Web interface. On the opened parameter-input page, enter CSE-665 to the Value box as the course_id and click on the Invoke button to retrieve the detailed information for this course. The running result of this method is shown in Figure 9.150.

Keep in mind the detailed information for this course and let's now try to update this course by running the Web method OracleUpdateSP(). To do that, close the current running result page and click on The Back button to return to the initial Web page. Click on the Web method OracleUpdateSP to open its parameter-input page. Enter the updating course information shown in Figure 9.151 into the associated Value boxes.

Click on the Invoke button to run this method. From the running result window, it can be found that the member data OracleOK is true, which means that this data updating is successful. Close the current running result window.

To confirm this course updating, click on the Back button to return to the initial page, and click on the Web method GetOracleCourseDetail to try to get back the detailed information for that updated course to validate this data updating. Enter CSE-665 into the CourseID box and click on the Invoke button to run this method. The running result of this method is shown in Figure 9.152. Compare this running result with the one shown in Figure 9.150. It can be found that this course has been updated.

Close the current running result window and click on the Back button to return to the initial page. Next let's test the Web method OracleDeleteSP().

Click on this method and enter a course_id for which you want to delete from the Course table, such as CSE-665, into the CourseID Value box, and click on the Invoke button to perform this data deleting. It can be found from the running result that the member data OracleOK is true, which means that this data deleting is successful. Close the current running result window.

![](bbox=[0.1, 0.69, 0.63, 0.925])

Figure 9.150 Running result of the Web method GetOracleCourseDetail.