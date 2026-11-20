```
protected: // create from serialization only
CMainFrame();
DECLARE_DYNCREATE(CMainFrame)

// Attributes
public:

// Operations
public:

// Overrides
public:
virtual BOOL PreCreateWindow(CREATESTRUCT& cs);

// Implementation
public:
virtual ~CMainFrame();
#ifdef _DEBUG
virtual void AssertValid() const;
virtual void Dump(CDumpContext& dc) const;
#endif

protected: // control bar embedded members
CToolBar m_wndToolBar;
CStatusBar m_wndStatusBar;

// Generated message map functions
protected:
afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
DECLARE_MESSAGE_MAP()
);
```

This class is derived from CFrameWnd, which provides most of the functionality required for our application frame window. The derived class includes two protected data members — m_wndToolBar, and m_wndStatusBar, which are instances of the MFC classes CToolBar, and CStatusBar, respectively. The toolbar provides buttons to access standard menu functions, and the status bar appears at the bottom of the application window.

# The Document Class

The definition of the CTextEditorDoc class that was created is:

```
// TextEditorDoc.h : interface of the CTextEditorDoc class
//
```

```
#pragma once
```

```
class CTextEditorDoc : public CDocument
{
protected: // create from serialization only
```