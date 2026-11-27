
![](img/6111abe16905abce988c6281cdf49178_979_0.png)

FIGURE 29.7. Moving a diagram model and then undoing the action showing element-by-element reversal of movement: (a) selected diagram, (b) moved diagram, (c–e) undoing movement of bend points, and (f–j) undoing movement of blocks. The connectors remain attached to bend points and block ports when they are moved in the undoing action (as expected).

## 29.5 SUMMARY

The Edit menu allows the software user to perform the following operations: Undo, Redo, Cut, Copy, Paste, Delete Grouped Items, Select All, and Add Multiple Blocks. The selection of all diagram model content involves adding the OnEditSelectAll() method to the CDiagramEngDoc class, in which the DetermineDiagramCoordinateExtrema() and DetermineDiagramCoordinateMinima() methods of the CSystemModel class are called to determine diagram-based extreme pseudo-CPoint values. The ResetSelectAll() method of the CDiagramEngDoc class is called by either CDiagramEngView::OnButtonDown() or CDiagramEngDoc::OnInitTrackMultipleItems() to cancel the Select All action.

The Cut, Copy, and Paste operations are implemented using the OnEditCut(), OnEditCopy(), and OnEditPaste() event-handler functions of the CDiagramEngDoc class, where in the first two methods, copies of diagram entities are made, and within the latter, block (“CBlock*”) and connection (“list<CConnection*>”) lists of a CClipboard object, “m_Clipboard”, residing in the CDiagramEngDoc class, are merged with the underlying system model.

The copying of blocks is initiated through the use of a virtual CBlock function, CopyBlockData(), that, depending on the derived runtime type of the block concerned, the correct block copy constructor is called. The copying of CConnection objects is done directly using the class copy constructor. Copy constructors are added for the main DiagramEng classes, CBlock, CBlockShape, CConnection, CPort, and the CBlock-derived block classes, and are in general of the form, CTypeName::CTypeName(const CTypeName &obj), where “CTypeName” and “obj” refer to the user-defined type and object, respectively, and member initialization should occur for a base class if appropriate.

The undoing (Edit/Undo) and redoing (Edit/Redo) of editing actions, initiated from the OnEditUndo() and OnEditRedo() event-handler functions of the CDiagramEngDoc class, involve creating a list of system model pointers (“list<CSystemModel*> m_lstSystemModel”) and saving or retrieving the addresses of system models to and from the list. The storing of models is performed by overriding the virtual CDocument::SetModifiedFlag() function, which chains to the base class version and also calls the SaveSystemModelToList() method, which uses a CSystemModel copy constructor to copy models, the addresses of which are added to the list. An assignment operator of the form, CTypeName &CTypeName::operator = (const CTypeName &obj), is also added to the CSystemModel class and is used in the undoing and redoing functions, where the address retrieved from the system model list, “m_lstSystemModel”, is dereferenced to access the system model, which is then assigned to the system model member object, “m_SystemModel” (of CDiagramEngDoc). Finally, the CDiagramEngView user interface update functions, OnUpdateEditUndo() and OnUpdateEditRedo(), are used to both enable and disable their corresponding Edit menu items depending on the value of the list index, “m_IndexSystemModel”.

## REFERENCES

- 1. C++ Reference, http://www.cppreference.com/wiki/, (accessed 2010).
- 2. Microsoft Developer Network Library Visual Studio 6.0, Microsoft® Visual Studio™ 6.0 Development System, Microsoft Corporation, 1998.

## 30 Annotations

### 30.1 INTRODUCTION

At the current stage in the project development, a user can draw a model diagram on the palette consisting of blocks and adjoining connections, where the block graphics indicate the type of block being used. However, it is difficult to discern what the underlying diagram represents without annotations describing, e.g., the independent and dependent variables, signal forms, mathematical expressions, feedback loops, and the inclusion of general notes to add clarifying detail to the system being modeled. Hence, annotations are required and these should be made, in their most general form, at the system model level, rather than be associated with specific diagram entities, e.g., blocks or connections. Annotation objects stored in the CSystemModel class may also make for easier data management, since then, changes need to be made to the CSystemModel class methods rather than numerous other diagram-entity classes, e.g., the CConnection and CBlock-based classes.

New classes, member methods, and variables need to be added to the project to allow the user to enter information describing the model. A CAnnotation class working in conjunction with a CAnnotationDialog class, to allow description-centric user input through the use of a dialog window, appears to be appropriate, and the CSystemModel class could then contain a list of pointers-to-CAnnotation, i.e., “list<CAnnotation*> m_lstAnnotation”, to hold all the annotation instances for the model. The topics that need to be addressed, which will ultimately involve making various changes or additions to existing code, are listed as follows, where specific details are provided in the ensuing sections:

- 1. Add a CAnnotation Class to the Project.
- 2. Add an Annotation Dialog Window to the Project.
- 3. Add an Annotation to a System Model.
- 4. Delete Annotations.
- 5. Move Annotations.
- 6. View Menu–Based Actions.
- 7. Format Menu–Based Actions.
- 8. Edit Menu–Based Actions.
- 9. Serialize of the CAnnotation Class.

### 30.2 ADD A CAnnotation CLASS TO THE PROJECT

An annotation is essentially a string describing a system model entity and in its most basic form includes the attributes string content, font, style, size, color, and location. Hence, add a new generic class to the project by right-clicking on “DiagramEng classes” in the ClassView tab of the Workspace pane and choose New Class. Add the private member variables shown in the class declaration in the following that will represent an annotation instance, i.e., the integer variable, “m_iSize”, the CPoint variable, “m_ptPosition” and the CString variables, “m_strAnnotation”, “m_strColor”, “m_strFont”, and “m_strStyle”. In addition, add the public accessor methods whose declarations and definitions are listed as follows.

- 1. int CAnnotation::GetSize(void) const
- 2. void CAnnotation::SetSize(int size)
- 3. CPoint CAnnotation::GetPosition(void) const
- 4. void CAnnotation::SetPosition(CPoint point)
- 5. CString CAnnotation::GetStringAnnotation(void) const
- 6. void CAnnotation::SetStringAnnotation(CString an)
- 7. CString CAnnotation::GetColor(void) const
- 8. void CAnnotation::SetColor(CString color)
- 9. CString CAnnotation::GetStringFont(void) const
- 10. void CAnnotation::SetStringFont(CString font)
- 11. CString CAnnotation::GetStyle(void) const
- 12. void CAnnotation::SetStyle(CString style)

```cpp
// Annotation.h: interface for the CAnnotation class.
//
/////////////////////////////////////////////////////////////////////////////

#if !defined(AFX_ANNOTATION_H__B3108C7E_DAD7_45B3_BB3E_2711F6679D78__INCLUDED_)
#define AFX_ANNOTATION_H__B3108C7E_DAD7_45B3_BB3E_2711F6679D78__INCLUDED_

#if _MSC_VER > 1000
#pragma once
#endif // _MSC_VER > 1000

class CAnnotation
{
public:
	void SetStyle(CString style);
	CString GetStyle(void) const;
	void SetStringFont(CString font);
	CString GetStringFont(void) const;
	void SetColor(CString color);
	CString GetColor(void) const;
	void SetStringAnnotation(CString an);
	CString GetStringAnnotation(void) const;
	void SetPosition(CPoint point);
	CPoint GetPosition(void) const;
	void SetSize(int size);
	int GetSize(void) const;
	CAnnotation();
	virtual ~CAnnotation();

private:
	int m_iSize;
	CPoint m_ptPosition;
	CString m_strAnnotation;
	CString m_strColor;
	CString m_strFont;
	CString m_strStyle;
};
```
