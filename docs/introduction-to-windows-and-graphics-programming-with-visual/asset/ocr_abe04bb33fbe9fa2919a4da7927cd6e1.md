In this project, the OnKeyDown function serves to update m_KeyStruck whenever a key is pressed. The latest value of m_KeyStruck is then displayed by WriteToScreen when needed. The coding required to make this demonstration project work can be explored in the KeyStrikeMv example of Chap43_KeyStrikeMv. The code is described in detail in the section below.

# 4.4.1 Coding for KeyStrikeMv

Load the project KeyStrikeMv into Visual C++ from the folder Chap43_KeyStrikeMv so that we can explore the coding necessary to take advantage of the view class member variable m_KeyStruck. The first step is to consider the initialization of m_KeyStruck as the program starts to execute. This initialization is performed in the view class constructor function CKeyStrikeMvView located in the file KeyStrikeMvView.cpp. You can find it easily by clicking on the constructor function CKeyStrikeMvView in the Class View window. The listing is shown in Table 4.4 below. Line 03 is the initialization statement automatically inserted by the Add Member Variable Wizard as the member variable m_KeyStruck is added to the view class. The default initialization to “0” provided by the Wizard may be seen at line 03. When an override of this initialization is desired, it can be easily done by adding code immediately after the “TODO:...” instruction in line 05 of Table 4.4. In this case, an initial value of “0” ASCII will not be overridden since it corresponds to a null (i.e. empty) character and is satisfactory for our application.

The next coding to consider is in the OnDraw function of Table 4.5. For this project, only Line 07 has been added to the Application Wizard

```
Table 4.4 Listing of CKeyStrikeMvView from KeyStrikeMvView.cpp

01 /* This is the CKeyStrikeMvView function */
02 CKeyStrikeMvView::CKeyStrikeMvView()
03 : m_KeyStruck(0)
04 {
05 // TODO: add construction code here
06 }
```