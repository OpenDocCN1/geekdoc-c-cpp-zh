
If an edit box is editable and the user starts typing in it, the new characters would display. As the user is typing, the caret moves from left to right (for US English). The user can also move the caret back and forth using the Backspace, Delete, Home, End, or the arrow keys. At any time you can find out the current position of the caret by calling the CWnd::GetCaretPos() method. Its syntax is:

```
static CPoint PASCAL GetCaretPos();
```

This method retrieves the left (x) and bottom (y) coordinates of the caret in the control that called it. These coordinates represent the member variables of a CPoint that this method returns. The measures are relative to the control and not the control's parent.

Here is an example:

```
void CDialogCaret::CaretPosition(void)
{
    CEdit *editBookTitle;
    CStatic *stcCaretPos;
    CPoint CrtPos;
    char Msg[40];

    editBookTitle = reinterpret_cast<CEdit *>(GetDlgItem(IDC_BOOK_TITLE));
    stcCaretPos = reinterpret_cast<CStatic *>(GetDlgItem(IDC_CARET_POS));

    CrtPos = editBookTitle->GetCaretPos();
    sprintf(Msg, "Caret Position: (%d, %d)", CrtPos.x, CrtPos.y);
    stcCaretPos->SetWindowText(Msg);
}
```

```
void CDialogCaret::OnButtonDown(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    CaretPosition();

    CDialog::OnButtonDown(nFlags, point);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_503_0.png)

If you want to hide the characters that display in an edit box, you can set the Password property to True. To do this programmatically, add the ES_PASSWORD style to the edit control. This style makes the edit control displays each character, or changes each one of its characters into an asterisk. If you prefer another symbol for the password style, call the CEdit::SetPassword() method. Its syntax is:

```
void SetPasswordChar(TCHAR ch);
```

This method takes as argument the character that you want to use.

If an edit box is configured to display an asterisk character and you want to find out what that character is, call the CEdit::GetPasswordChar(). Its syntax is:

```
TCHAR GetPasswordChar() const;
```

This method takes no argument but returns the symbol used to mask the characters of a password-configured edit box.

By default, an edit box is configured to display or receive text of any alphabetic and non-alphabetic character. The alphabetic letters are received by their case and kept like that, uppercase and lowercase. If you want to convert an edit box characters to uppercase, set the Uppercase property to True or programmatically add the ES_UPPERCASE style. In the same way, to convert the characters to lowercase, either at design time set the Lowercase property to True or programmatically add the ES_LOWERCASE style. The non-alphabetic characters are not treated by their case.

If you want, you can configure the edit box to allow only numeric characters. This is done by setting the Number property to True.

By default, the characters entered in an edit box start their positioning to the left, which is the default for regular text. You can align its value to the center or the right by selecting the desired value from the Align Text combo box. Any of these three alignment modes can also be set programmatically by adding either the ES_LEFT, the ES_CENTER, or the ES_RIGHT style.

As mentioned above, the value of an edit box is of high interest to you and your users. If you want to retrieve the value of an edit box, call the CWnd::GetWindowText() method. If you want to display or change the text of an edit box, call the CWnd::SetWindowText() method. As we have seen in the past, SetWindowText() takes a constant pointer to null-terminated string (LPCTSTR) and displays its value in the edit. This method is very convenient if you had added a CEdit variable to your edit control. If you have added the variable as a CString, you can use the CString::Format() method to change or format the value to display in an edit box.

## Practical Learning: Configuring Edit Boxes

- 1. The Clarksville Ice Cream application should still be opened. Using the Add Resource dialog box, add a new dialog:

![](img/8d750926e7c1e0d6ded8725292a4384d_505_0.png)

- 2. Design the dialog box as follows:

![](img/8d750926e7c1e0d6ded8725292a4384d_505_1.png)

| Control | ID | Caption | Other Properties |
|---|---|---|---|
| Dialog Box | IDD_DLG_ACCOUNT | Employee Account Setup | |
| Static Text | | &Full Name | |
| Edit Box | IDC_FULL_NAME | | Read-Only = True |
| Static Text | | &Suggested Username: | |
| Edit Box | IDC_USERNAME | | Lowercase = True |
| Static Text | | &Password | |
| Edit Box | IDC_PASSWORD | | Password = True |
| Static Text | | &Confirm Password | |
| Edit Box | IDC_CONF_PASSWORD | | Password = True |
| Button | IDC_BTN_VALIDATE | &Validate | |

- 3. Create a class for the dialog box and name it CAccountDlg

![](img/8d750926e7c1e0d6ded8725292a4384d_506_0.png)

- 4. Display the new dialog box, right-click the Suggested Username edit box and click Add Variable

- 5. Set the Variable Name to **m_StrUsername**

- 6. Set its **Category** to Value

- 7. Set the Maximum Characters to **5**

- 8. Add control and value variables to the controls as follows:

| Control | ID | Control Variable | Value Variable | Max Chars |
| :--- | :--- | :--- | :--- | :--- |
| Edit Box | IDC_FULL_NAME | | m_StrFullName | |
| Edit Box | IDC_USERNAME | m_Username | m_StrUsername | 5 |
| Edit Box | IDC_PASSWORD | m_Password | m_StrPassword | 14 |
| Edit Box | IDC_CONF_PASSWORD | | m_StrContPassword | |

- 9. Display the main form.

- 10. Add a button under the Web Site edit box and its **Caption** to **Account Setup&p**

- 11. Change the Identifiers of the edit boxes and the button from left to right and from top to bottom as follows: IDC_DATE_HIRED, IDC_EMPLOYEE_NBR, IDC_FIRST_NAME, IDC_MI, IDC_LAST_NAME, IDC_ADDRESS, IDC_SUITE, IDC_CITY, IDC_STATE, IDC_ZIP_CODE, IDC_HOME_PHONE, IDC_WORK_PHONE, IDC_EMAIL_ADDRESS, IDC_WEB_SITE, IDC_BTN_ACCOUNT

- 12. Set the **Disabled** property of the Account Setup button to True

- 13. Set the **Uppercase** of the MI edit box to True

- 14. Add some CString value and a CButton Control variables to the controls as follows:

| Control | Identifier | Value Variable | Control Variable | Max Chars |
| :--- | :--- | :--- | :--- | :--- |
| Edit Box | IDC_FIRST_NAME | m_StrFirstName | | |
| Edit Box | IDC_MI | m_StrMI | | 1 |
| Edit Box | IDC_LAST_NAME | m_StrLastName | | |
| Button | IDC_BTN_ACCOUNT | | m_BtnAccount | |

- 15. Add a **BN_CLICKED** Event Handler to the button associated with the view class and implement it as follows:

```
void CExerciseView::OnBnClickedBtnAccount()
{
    // TODO: Add your control notification handler code here
    // Take over from the application
    UpdateData();

    // Get the full name by appending the last name to the first
    CString FullName = m_StrFirstName + " " + m_StrLastName;
    // Create a temporary username made of the
    // first letter of the first name + the last name
    CString TempUsername = m_StrFirstName.Left(1) + m_StrLastName;
    // Make an attempt to create a username made of 5 letters
    CString SuggestedUsername = TempUsername.Left(5);

    // What if the attempted username is less than 5 characters
    if (TempUsername.GetLength() < 5)
    {
        // Since the username is < 5 characters,
        // add some digits to make it valid
        SuggestedUsername = TempUsername + "1234";
        // now that we have a username with at least 5 letters,
        // Retrieve only the first 5 to create a new username
        SuggestedUsername = SuggestedUsername.Left(5);
    }

    // It is time to access the Employee Account Setup dialog box
    CAccountDlg Dlg;

    // Transfer the full name to the Employee Account Setup dialog box
    Dlg.m_StrFullName.Format("%s", FullName);
    Dlg.m_StrUsername.Format("%s", SuggestedUsername);

    // Display the Employee Account Setup dialog box
    Dlg.DoModal();

    // Hand the operations back to the application
    UpdateData(FALSE);
}
```

- 16. On top of the current source file, include the AccountDlg.h header file

```
#include "stdafx.h"
#include "Clarksville Ice Cream1.h"

#include "ExerciseDoc.h"
#include "ExerciseView.h"
#include "AccountDlg.h"
```

- 17. Test the application and return to MSVC

- 18. Open the Geometry application. If you do not have it, open the Geometry4 application that accompanies this book.

- 19. Open each IDD_CIRCULAR dialog

- 20. Click the top Radius edit box. Press and hold Ctrl. Then click each one of the other boxes to select them. Then release Ctrl

- 21. On the Properties window, set the Align Text property to Right

- 22. In the same way, set the Align Text property of the edit boxes of the IDD_G3D and the IDD_QUADRILATERAL dialog boxes to Right
