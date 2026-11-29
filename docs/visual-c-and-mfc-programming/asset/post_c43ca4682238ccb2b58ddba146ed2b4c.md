
| MK_MBUTTON | The middle mouse button is down |
| MK_RBUTTON | The right mouse button is down |
| MK_SHIFT | A Shift key was held down when the user double-clicked |

The point argument specifies the location of the mouse pointer in x (horizontal) and y (vertical) coordinates.

### 4.5.5 Mouse Moving

After pressing one of the mouse buttons, depending on the requirement, the user may not need to immediately release the button. Another action performed with the mouse consists of clicking and holding the mouse button down, then dragging in a chosen direction. This action refers to the mouse moving. When this is done a WM_MOUSEMOVE message is sent. Its syntax is:

```
afx_msg void OnMouseMove(UINT nFlags, CPoint point);
```

The nFlags argument specifies what button is held down or what key is pressed in combination with the button that is held down while the mouse pointer is moving. This argument can have one of the following values:

| Value | While the mouse is moving |
| MK_CONTROL | A Ctrl key is held down |
| MK_LBUTTON | The left mouse button is down |
| MK_MBUTTON | The middle mouse button is down |
| MK_RBUTTON | The right mouse button is down |
| MK_SHIFT | A Shift key was held down |

The point argument specifies the current location of the mouse pointer in x (horizontal) and y (vertical) coordinates at the time the message is captured.

## 4.6 Anytime Messages

### 4.6.1 Introduction

The messages we have used so far belong to specific events generated at a particular time by a window. Sometimes in the middle of doing something, you may want to send a message regardless of what is going on. This is made possible by a function called SendMessage(). Actually, there are two SendMessage() versions available.

The Win32 API version of the SendMessage() function has the following syntax:

```
LRESULT SendMessage(HWND hWnd, UINT Msg, WPARAM wParam, LPARAM lParam);
```

The MFC version is carried by the CWnd class and declared as follows:

```
LRESULT SendMessage(UINT Msg, WPARAM wParam, LPARAM lParam);
```

Because the Win32 version is considered global, if you want to use it, you must precede it with the scope access operator "::" as in:

```
::SendMessage(WhatToDo);
```

The hWnd argument is the object or control that is sending the message. The Msg argument is the message to be sent. The wParam and the lParam values depend on the message that is being sent.

### 4.6.2 Sending Messages

The advantage of using the SendMessage() function is that, when sending this message, it would target the procedure that can perform the task and this function would return only after its message has been processed. Because this (member) function can sometimes universally be used, that is by any control or object, the application cannot predict the type of message that SendMessage() is carrying. Therefore, (the probable disadvantage is that) you must know the (name or identity of the) message you are sending and you must provide accurate accompanying information (like sending a letter with the right stamp; imagine you send a sexy letter to your grand-mother in Australia about her already dead grand-grand-father who is celebrating his first job while he has just become 5 years old).

In order to send a message using the SendMessage() function, you must know what message you are sending and what that message needs in order to be complete. For example, to change the caption of a window at any time, you can use the WM_SETTEXT message. The syntax to use would be:

```
SendMessage(WM_SETTEXT, wParam, lParam);
```

Obviously you would need to provide the text for the caption you are trying to change. This string is carried by the lParam argument as a null-terminated string. For this message, the wParam is ignored.

### Practical Learning: Sending Messages

- 1. To process a message using the SendMessage() function, change the OnRButtonUp() event as follows:

```
void CMainFrame::OnRButtonUp(UINT nFlags, CPoint point)
{
    const char *Msg = "This message was sent";
    SendMessage(WM_SETTEXT, 0, (LPARAM)(LPCTSTR)Msg);
}
```

- 2. Test the application and return to MSVC

![](img/8d750926e7c1e0d6ded8725292a4384d_132_0.png)

## Chapter 5: The Document/View Architecture

- Overview of the Document/View Architecture
- The Single Document Interface
- SDI Improvements
- The Multiple Document Interface
- The AppWizard

## 5.1 Overview of the Document/View Architecture

### 5.1.1 Introduction

The Document/View architecture is the foundation used to create applications based on the Microsoft Foundation Classes library. It allows you to make distinct the different parts that compose a computer program including what the user sees as part of your application and the document a user would work on. This is done through a combination of separate classes that work as an ensemble.

The parts that compose the Document/View architecture are a frame, one or more documents, and the view. Put together, these entities make up a usable application.

### 5.1.2 The View

A view is the platform the user is working on to do his or her job. For example, while performing word processing, the user works on a series of words that compose the text. If a user is performing calculations on a spreadsheet application, the interface the user is viewing is made of small boxes called cells. Another user may be in front of a graphic document while drawing lines and other geometric figures. The thing the user is staring at and performing changes is called a view. The view also allows the user to print a document.

To let the user do anything on an application, you must provide a view, which is an object based on the CView class. You can either directly use one of the classes derived from CView or you can derive your own custom class from CView or one of its child classes.

### 5.1.3 The Document

A document is similar to a bucket. It can be used to hold or carry water and that water can be retrieved when needed. For a computer application, a document holds the user's data. For example, after working on a text processor, the user may want to save the file. Such an action creates a document and this document must reside somewhere. In the same way, to use an existing file, the user must locate it, open it, and make it available to the application. These two jobs and many others are handled behind the scenes as a document.

To create the document part of this architecture, you must derive an object from the CDocument class.

### 5.1.4 The Frame

As its name suggests, a frame is a combination of the building blocks, the structure (in the English sense), and the borders of an item. A frame gives “physical” presence to a window. A frame defines the location of an object with regards to the Windows desktop. A frame provides borders to a window, borders that the user can grab to move, size, and resize the object. The frame is also a type of desk that holds the tools needed on an application.

An application cannot exist without a frame. As we saw in previous lessons, to provide a frame to an application, you can derive a class from CFrameWnd.

### 5.1.5 The Document/View Approach

To create an application, you obviously should start by providing a frame. This can be taken care of by deriving a class from CFrameWnd. Here is an example:

```
class CMainFrame : public CFrameWnd
{
    DECLARE_DYNCREATE(CMainFrame)
    DECLARE_MESSAGE_MAP()
};
```

To give "physical" presence to the frame of an application, you can declare an OnCreate() method. Here is an example:

```
class CMainFrame : public CFrameWnd
{
    DECLARE_DYNCREATE(CMainFrame)
    afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
    DECLARE_MESSAGE_MAP()
};
```

The easiest way you can implement this method is to call the parent class, CFrameWnd, to create the window. As we have seen in the past, if this method returns 0, the frame has been created. It returns -1, this indicates that the window has been destroyed. Therefore, you can create a frame as follows:

```
int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    // Call the base class to create the window
    if( CFrameWnd::OnCreate(lpCreateStruct) == 0 )
        return 0;

    // else is implied
    return -1;
}
```

To allow users to interact with your application, you should provide a document. To do this, you can derive a class from CDocument so you can take advantage of this class. If you do not plan to do anything with the document, you can just make it an empty class. Here is an example:

```
class CExerciseDoc : public CDocument
{
    DECLARE_DYNCREATE(CExerciseDoc)
    DECLARE_MESSAGE_MAP()
};
```

Besides the few things we have learned so far, your next big decision may consist on the type of application you want to create. This is provided as a view. The most fundamental class of the view implementations in the MFC is CView. Because CView is an abstract
