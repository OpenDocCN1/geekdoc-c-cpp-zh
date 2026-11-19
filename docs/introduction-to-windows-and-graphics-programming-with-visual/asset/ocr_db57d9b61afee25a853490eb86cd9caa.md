# 7.5 Scrolling with Multiple Documents (Version 4.0)

We now move on to develop Version 4.0 of SnapDraw which includes the ability to scroll over each of the document windows operating in the program window and to carry out the full size printing of a standard page in landscape orientation. The new revision is located in the folder Chap74_SnapDraw. As you build and execute it, notice the scroll bars in each window which allow you to scroll over the document's pixel grid. Also, when you select landscape orientation and print a document, you will see it in its proper size. By clicking File > Print Preview, you will see the full landscape page. This version of SnapDraw is based on our earlier introduction of the MM_LOENGLISH mapping mode for the program SimpleDrawPrint discussed in Section 5.7.

The revision of SnapDraw 3.0 to obtain SnapDraw 4.0 requires a few coding changes to change the base class of CSnapDrawView from the original default of CView to the scrolling class CScrollView. In Section 5.7, while setting up the SimpleDrawPrint program, we made the change in base class to CScrollView in the initial set up of the MFC Application project. There we used the Generated Classes window to select CScrollView as the base class. At this point we are now working on an established program and we would like to change the base class without reconstructing the whole project. To do this with minimal effort, we start near the top of the header file SnapDrawView.h with the statement which declares the class CSnapDrawView as derived from CView. This initial statement of the declaration should be changed from:

```
class CSnapDrawView : public CView
```

to:

```
class CSnapDrawView : public CScrollView
```

In addition, there are two lines at the top of the file SnapDrawView.cpp (right after the “include” statements) that also require a change to reflect the new base class. These two lines should be edited to read:

```
IMPLEMENT_DYNCREATE(CSnapDrawView, CScrollView)
BEGIN_MESSAGE_MAP(CSnapDrawView, CScrollView)
```