# Table 6.2 Listing of CMenuDrawView from MenuDrawView.cpp (Ver. 2.0)

```
01 /* This is the listing of CMenuDrawView #*/
02 CMenuDrawView::CMenuDrawView()
03 //: m_LineStyle(T(""))
04 {
05 // TODO: add construction code here
06 m_LineStyle = "Solid";
07 m_SolidPen.CreatePen (PS_SOLID, 2, RGB(0,0,255));
08 m_DashedPen.CreatePen (PS_DASH, 1, RGB(0,0,255));
09 }
```

The project MenuDraw Version 2.0 contains this change and you will find it in the folder Chap6\2_MenuDraw. You can build and execute it to become familiar with Version 2. Draw several lines and then click on Line Style to see what it does. In the rest of this section we will start with the previous program MenuDraw Version 1.0 and revise it into MenuDraw 2.0.

The first step in revising Version 1 is to provide a dashed pen and a solid pen in the view class. To do this we create the CPen objects m_DashedPen and m_SolidPen as member variables of CMenuDrawView. We do it by right clicking on CMenuDrawView in the Class View window and selecting Add > Add Variable. The class name CPen is used for the variable type in both cases. Since we won't need m_BluePen any longer, it can be deleted. To do so, double click on m_BluePen in the Workspace window. This will take you to the line in the declaration of the class CMenuDrawView where m_BluePen is declared as a member variable. You can simply delete this line or use "/*" to comment it out. When you finish, notice that m_BluePen no longer appears as a member variable in the view class. You will also want to remove the statement initializing m_BluePen from the constructor function CMenuDrawView. In addition to adding the new pen objects, we will need to add one more member variable to the view class. This will define whether we are in dashed mode or solid mode. Let's call the new variable m_LineStyle and declare it as a CString variable type.

We initialize m_LineStyle, m_SolidPen and m_DashedPen in the view class constructor function CMenuDrawView as shown in Table 6.2. Here you can see that at line 03 we have commented out the default