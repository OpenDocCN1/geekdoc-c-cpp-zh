AccountNumber, InterestRate, and Balance, as well as the backing fields for the properties. The class also has a parameterless constructor that initializes the backing fields to default values.

Step 4: Click Project on the Visual Studio menu bar and then select Add Class.... The Add New Item window should appear. Make sure Class is selected as the type of item. Change the default filename to CDAccount.cs and then click the Add button. This adds a source code file named CDAccount.cs to the project.

Step 5: The CDAccount.cs file should now be displayed in the code editor. Complete the code for the CDAccount class as follows:
• At the end of the class header type : SavingsAccount to indicate that this class is derived from the SavingsAccount class. (See line 9 in Program 10-4.)
• Type the code shown in lines 11–25 in Program 10-4. The class code is very straightforward. It declares a property named MaturityDate as well as the backing field for the property. The class also has a parameterless constructor that initializes the backing field to an empty string.

Step 6: Open the Form1.cs file in the code editor. Type the comments and code for the GetCDData method, shown in lines 25–57 of Program 10-5. Notice in line 23 that the method has a CDAccount parameter named account. When we call this method, we pass a CDAccount object to it as an argument.
The purpose of the GetCDData method is to read the data that the user has entered into the form’s text boxes and store that data in the account object’s properties. The values that have been entered for the interest rate and the balance are validated.

Step 7: Next, you create Click event handlers for the Button controls. Switch your view to the Form1 form in the Designer. Double-click the createObjectButton control. This opens the Form1.cs file in the code editor, and you will see an empty event handler named createObjectButton_Click. Complete the event handler by typing the code shown in lines 61–71 in Program 10-5. Let’s review this code:
Line 62: This statement creates a CDAccount object in memory, referenced by a variable named myAccount.
Line 65: This statement calls the GetCDData method, passing the myAccount object as an argument. After the method executes, the myAccount object’s properties will be set to the values entered by the user.
Lines 68–71: These statements display the values of the myAccount object’s properties.

Step 8: Switch your view back to the Form1 form in the Designer and double-click the exitButton control. In the code editor you will see an empty event handler named exitButton_Click. Complete the event handler by typing the code shown in lines 76–77 in Program 10-5.

Step 9: Save the project. Then, press [key icon] on the keyboard or click the Start Debugging button ([play icon]) on the toolbar to compile and run the application. When the application runs, enter some sample data in the TextBox controls and click the Create Object button. You should see the values that you entered displayed in the Object Properties group box. Figure 10-8 shows an example. Click the Exit button when you are finished.