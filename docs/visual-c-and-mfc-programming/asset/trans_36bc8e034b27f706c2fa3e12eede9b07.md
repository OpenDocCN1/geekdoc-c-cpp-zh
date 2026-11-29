

![](img/8d750926e7c1e0d6ded8725292a4384d_480_0.png)

- 28. Close it and return to MSVC

- 29. Add an IDD_PROPPAGE_LARGE dialog. Delete its TODO line. Change its Caption to Personal Information and its ID to IDD_PERS_INFO

- 30. Add A New Class for the new dialog box. Name it CPersonalInfo and base it on CPropertyPage

- 31. Add another IDD_PROPPAGE_LARGE dialog. Delete its TODO line. Change its Caption to Education and Experience and its ID to IDD_EDUC_EXP

- 32. Add A New Class for the new dialog box. Name it CEducExperience and base it on CPropertyPage

- 33. Add another IDD_PROPPAGE_LARGE dialog. Delete its TODO line. Change its Caption to New Employee Survey and its ID to IDD_EMPL_SURVEY

- 34. Add A New Class for the new dialog box. Name it CEmpSurvey and base it on CPropertyPage

- 35. Add an OnInitDialog event for each of the classes we have previously added to the application (MSVC 6: display the ClassWizard, select the class such as CCompanyForms in the Object IDs and, in the Messages list, double-click WM_INITDIALOG. MSVC 7: in the Class View, click the class such as CCompanyForms and, in the Properties window, click the Overrides button then, in the OnInitDialog combo box, select the only item in the list)

- 36. Add A New MFC Class named CEmpAppSheet and based on CPropertySheet

- 37. In the header of the new property sheet class, delete the constructor that takes a null-terminated string as argument and add the previously created property page:

```
#pragma once
#include "EducExperience.h"
#include "PersonalInfo.h"
#include "EmpSurvey.h"

// CEmpAppSheet
class CEmpAppSheet : public CPropertySheet
{
DECLARE_DYNAMIC(CEmpAppSheet)

public:
    CEmpAppSheet(UINT nIDCaption, CWnd* pParentWnd = NULL, UINT
    iSelectPage = 0);
    // CEmpAppSheet(LPCTSTR pszCaption, CWnd* pParentWnd = NULL, UINT
    iSelectPage = 0);
    virtual ~CEmpAppSheet();

protected:
    DECLARE_MESSAGE_MAP()

public:
    CPersonalInfo   PersInfo;
    CEduExperience  EduExp;
    CEmplSurvey     Survey;
};
```

- 38. Use the constructor to add each page:

```
CEmpAppSheet::CEmpAppSheet(UINT nIDCaption, CWnd* pParentWnd, UINT
iSelectPage)
:CPropertySheet(nIDCaption, pParentWnd, iSelectPage)
{
    AddPage(&PersInfo);
    AddPage(&EduExp);
    AddPage(&Survey);
}
```

- 39. To start the wizard when the user clicks OK on the property sheet, we will access the OnOK() event of the CCompanyForms class.
If you are using MSVC 6, display the ClassWizard. In the Class Name combo box and in the Object IDs list, select CCompanyForms. In the Messages list, double-click WM_ONOK
If you are using MSVC 7, in the Class View, click CCompanyForms. In the Properties window, click the Overrides button  In the OnOK combo box, select the only item in the list

- 40. Implement it as follows (in reality, the wizard should be displayed based on an item the user had selected in a property page but we have not covered any of the necessary controls that would be used to apply such a behavior):

```
// CompanyForms.cpp : implementation file
//

#include "stdafx.h"
#include "Associates.h"
#include "CompanyForms.h"
#include "EmplAppSheet.h"

...

void CCompanyForms::OnOK()
{
    // TODO: Add your specialized code here and/or call the base class
    CEmpAppSheet EmplSheet(AFX_IDS_APP_TITLE);

    EmplSheet.SetWizardMode();
    EmplSheet.DoModal();

    CPropertyPage::OnOK();
}
```

- 41. Test the application

## 15.5.2 Wizard Buttons

Like a property sheet, a wizard can be made of one or more pages (it is possible but not practical to have a wizard with only one page). A wizard you have just created may have the Back, Next, Cancel, and Help buttons:

![](img/8d750926e7c1e0d6ded8725292a4384d_482_0.png)

To exploit it, the user would click a Next or Back buttons. The Next button allows the user to access the page that succeeds the current one. The Back button implements the opposite, allowing the user to access the previous page. If the wizard is equipped with a Cancel button, the user can close and dismiss it at any time. This, by default allows you to ignore anything the user did on the wizard.

As with anything else in the world or programming, you should make your wizard intuitive and friendly. For example, on the first page, since there is no reason for the user to access the previous page, you should disable it. On the other hand, when the user gets to the last page, since there is no succeeding page, there is no need for a Next button. Consequently, you should replace it with a Finish button. Fortunately, the display of these buttons is not the most difficult thing to manage on a wizard.

In order to decide what button(s) should be available when a particular page is accessed, generate its **CPropertyPage::OnSetActive()** event. Its syntax is:

```
virtual BOOL OnSetActive();
```

This event fires when a page of your choice is accessed, allowing you to do what you want on the wizard page. One of the actions you can take when a page displays is to decide what button(s) should be displayed on the wizard. The buttons of a wizard are managed through the **CPropertySheet::SetWizardButtons()** method. Its syntax is:

```
void SetWizardButtons(DWORD dwFlags);
```

The dwFlags argument is a constant or a combination of values that defines the buttons to display. The possible values are PSWIZB_BACK for the Back button, PSWIZB_NEXT for the Next button, PSWIZB_FINISH for the Finish button, and PSWIZB_DISABLEDFINISH to disable Finish button disabled.

On the first page, to display the Next button while disabling the Back button, you can pass only the PSWIZB_NEXT value. On the last page, you should display the Back and the Finish buttons. All pages between the first and the last should display the Back and the Next buttons, unless you have a reason to do otherwise.

To add your own button to the wizard, you can use the same approach we saw earlier. Here is an example:

```
CMyWizardSheet::OnInitDialog()
{
    BOOL bResult = CPropertySheet::OnInitDialog();

    CButton *btnWhatever = new CButton;
    btnWhatever->Create("Whatever", WS_CHILD | WS_VISIBLE,
                        CRect(10, 362, 126, 385), this, 0x122);

    return bResult;
}
```

When the user clicks the Back button, the CPropertyPage::OnWizardBack() event fires, giving you the opportunity to do what you judge necessary. Its syntax is:

```
virtual LRESULT OnWizardBack();
```

You should use this event on a page that has the Back button and if this button is enabled. When the user clicks the Next button, the CPropertyPage::OnWizardNext() event fires, allowing you to take appropriate measures. Its syntax is:

```
virtual LRESULT OnWizardNext();
```

You should use this event on a page that has the Next button. When the user clicks the Finish button, the CPropertyPage::OnWizardFinish() event fires. Its syntax is:

```
virtual BOOL OnWizardFinish();
```

This event should be implement when either the user is on the last page that has the Finish button or at any time if the wizard has a permanent Finish button available on all pages.

### Practical Learning: Implementing Wizard Buttons

- 1. Access the events of the CPersonalInfo class and fire its OnSetActive.

- 2. Implement it as follows:

```
BOOL CPersonalInfo::OnSetActive()
{
    // TODO: Add your specialized code here and/or call the base class
    CPropertySheet *EmplSheet = reinterpret_cast<CPropertySheet *>(GetParent());
    EmplSheet->SetWizardButtons(PSWIZB_NEXT);
    return CPropertyPage::OnSetActive();
}
```

- 3. In the same way, fire the OnSetActive event of the CEduExperience class and implement it as follows:

```
BOOL CEduExperience::OnSetActive()
{
    // TODO: Add your specialized code here and/or call the base class
    CPropertySheet *EmplSheet = reinterpret_cast<CPropertySheet *>(GetParent());
    EmplSheet->SetWizardButtons(PSWIZB_BACK | PSWIZB_NEXT);
    return CPropertyPage::OnSetActive();
}
```

- 4. Once more fire the OnSetActive event of the CEmpSurvey class and implement it as follows:

```
BOOL CEmpSurvey::OnSetActive()
{
    // TODO: Add your specialized code here and/or call the base class
    CPropertySheet *EmplSheet = reinterpret_cast<CPropertySheet *>(GetParent());
    EmplSheet->SetWizardButtons(PSWIZB_BACK | PSWIZB_FINISH);
    return CPropertyPage::OnSetActive();
}
```

- 5. Test the application

![](img/8d750926e7c1e0d6ded8725292a4384d_484_0.png)

- 6. Close it and return to MSVC

## 15.6 Bitmap Buttons

