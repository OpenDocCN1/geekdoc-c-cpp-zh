This class is derived from CFrameWndEx, which provides most of the functionality required for our application frame window. The derived class includes four protected data members — m_wndMenuBar, m_wndToolBar, m_wndStatusBar, and m_UserImages — which are instances of the MFC classes CMFCMenuBar, CMFCToolBar, CMFCStatusBar, and CMFCToolBarImages, respectively. The first three of these objects create and manage the menu bar, the toolbar that provides buttons to access standard menu functions, and the status bar that appears at the bottom of the application window. The fourth object holds the images that are to appear on toolbar buttons.

The definition of the CTextEditorDoc class that was supplied by the MFC Application wizard is:

```
class CTextEditorDoc : public CDocument
{
protected: // create from serialization only
    CTextEditorDoc();
    DECLARE_DYNCREATE(CTextEditorDoc)
// Attributes
public:
// Operations
public:
// Overrides
public:
    virtual BOOL OnNewDocument();
    virtual void Serialize(CArchive& ar);
#if defined SHARED_HANDLERS
    virtual void InitializeSearchContent();
    virtual void OnDrawThumbnail(CDC& dc, LPRECT lprcBounds);
#endif // SHARED_HANDLERS
// Implementation
public:
    virtual ~CTextEditorDoc();
#ifdef _DEBUG
    virtual void AssertValid() const;
    virtual void Dump(CDumpContext& dc) const;
#endif
protected:
// Generated message map functions
DECLARE_MESSAGE_MAP()
#if defined SHARED_HANDLERS
    // Helper function that sets search content for a Search Handler
    void SetSearchContent(const CString& value);
#endif // SHARED_HANDLERS
#if defined SHARED_HANDLERS
private:
```