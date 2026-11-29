# # 7.8.3.1 Modify Existing Project to Create New Project

Open Windows Explorer and create a new folder Chapter 7 if you have not, and then browse to our project OracleUpdateDeleteRTObject from the folder DBProjects\Chapter 7 located at the accompanying ftp site (see Chapter 1). Copy the project OracleUpdateDeleteRTObject to our new folder C:\Chapter 7. Change the name of the project from OracleUpdateDeleteRTObject to OracleUpdateDeleteSP. Double-click on our new project OracleUpdateDeleteSP.csproj to open it.

On the opened project, perform the following modifications to get our desired project:

+   - Go to Project|OracleUpdateDeleteSP Properties menu item to open our project's property window. Change the Assembly name and the Default namespace from OracleUpdateDeleteRTObject to the OracleUpdateDeleteSP.

+   - Click on the Assembly Information button to open the Assembly Information dialog box. change the Title and the Product to OracleUpdateDeleteSP Click on OK to close this dialog box.

+   - Change the project namespace for all files from OracleUpdateDeleteRTObject to OracleUpdateDeleteSP using the Find and Replace dialog box.

Go to the File|Save All to save these modifications. Now we are ready to modify our codes based on our new project OracleUpdateDeleteSP:

The code modifications include the following parts:

+   1. Replace the query string in the Update button's Click method in the Faculty Form with the name of the data updating stored procedure that will be developed in the next section to allow the method to call the related stored procedure to perform the data updating action.

+   2. Replace the query string in the Delete button's Click method in the Faculty Form with the name of the data deleting stored procedure that will be developed in the next section to allow the method to call the related stored procedure to perform the data deleting action.

Normally, these modifications should be performed after stored procedures have been created in the Oracle database since we need some information from these created stored procedures, such as the name of the stored procedure and the names of the input parameters to the stored procedure. Because of the similarity between this project and the last one, we assumed that we knew information and we can put them into our methods in advance when we perform the coding modifications. This assumed information includes:

+   1. The name of the data updating stored procedure—UpdateFaculty_SP.

+   2. The names of the input parameters—prefix is an **in** before each parameter's name that is equal to each column's name in the Faculty table in our sample database.

+   3. The name of the input dynamic parameter—FacultyName.

+   4. The name of the data deleting stored procedure—DeleteFaculty_SP.

+   5. The name of the input dynamic parameter—FacultyName.

Based on these assumptions, we can first modify our coding in the Update button's Click method. The key point is that we need to remember the names of these parameters and the name of the stored procedure, and put them into our stored procedure later when we developed it in the next section.