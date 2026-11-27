

```cpp
list<CBlock*>::iterator it_blk;
list<CCConnection*> &con_list = m_SystemModel.GetConnectionList();
//list<CCConnection*> &con_list_cb = m_Clipboard.GetConnectionList();
list<CCConnection*>::iterator it_con;

// -- IF A RUBBER BAND HAS BEEN CREATED
if (m_RubberBandCreated == 1)
{
// Create a temp tracker since m_RectTracker will have its coords
updated when the rubber band is moved.
temp_tracker = m_RectTracker;

// -- ITERATE THROUGH BLOCKS
for(it_blk = blk_list.begin(); it_blk != blk_list.end(); it_blk++)
{
// Get block properties
blk_posn = (*it_blk)->GetBlockPosition();
blk_width = (*it_blk)->GetBlockShape().GetBlockWidth();
// Determine if item lies within rubber band
intersected = DetermineCurrentAndIntersectRects
(temp_tracker, blk_posn, (blk_width*0.5));
if(intersected)
{
//COPY BLOCK TO CLIPBOARD BLOCK LIST
//pBlock = (*it_blk)->CopyBlockData();
//blk_list_cb.push_back(pBlock);
}
}// end for it_blk

// -- ITERATE THROUGH ALL CONNECTIONS (of this model)
for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
{
// -- CHECK HEAD OR TAIL POINT SELECTED (denoting connection
selection)
// -- Get Tail Point
tail_pt = (*it_con)->GetConnectionPointTail();
// Determine if item lies within rubber band
intersected_tail = DetermineCurrentAndIntersectRects
(temp_tracker, tail_pt, delta);
// -- Get Head Point
head_pt = (*it_con)->GetConnectionPointHead();
// Determine if item lies within rubber band
intersected_head = DetermineCurrentAndIntersectRects
(temp_tracker, head_pt, delta);
// -- Check if head or tail points circumscribed
if (intersected_tail || intersected_head)
{
// COPY CONNECTION TO CLIPBOARD CONNECTION LIST
// pCon = new CConnection(**it_con);
// con_list_cb.push_back(pCon);
}
}// end for it_con
```

```cpp
// Reset member vars.
m_iRubberBandCreated = 0; // end the rubber band state
SetKeyFlagTrack(0); // reset the key-based track flag since
tracking aborted
// Set flags
SetModifiedFlag(TRUE); // set the doc. as having been modified
to prompt user to save
UpdateAllViews( NULL); // indicate that sys. should redraw.
}// end if m_iRubberBandCreated
} // DiagramEng (end)
```

CDiagramEngDoc::OnEditCopy() 函数的结构与 OnEditCut() 类似，不同之处在于不删除基于系统模型的实体，即块或连接。此外，开发者会注意到，只能剪切或复制整个连接，而不能剪切或复制单个基于连接的折点：这是因为折点与连接对象相关联，不被视为独立实体。

```cpp
void CDiagramEngDoc::OnEditPaste()
{
 // TODO: Add your command handler code here
 // DiagramEng (start)
 list<CBlock*> &blk_list = m_SystemModel.GetBlockList();
 //list<CBlock*> &blk_list_cb = m_Clipboard.GetBlockList();
 list<CBlock*>::iterator it_blk;
 list<CConnection*> &con_list = m_SystemModel.GetConnectionList();
 //list<CConnection*> &con_list_cb = m_Clipboard.GetConnectionList();
 GetConnectionList();
 list<CConnection*>::iterator it_con;
 // Add clipboard block list contents to end of system model block
 // merge() merges the arg list into the list upon which merge() is
 // called leaving, the arg list empty.
 //blk_list.merge(blk_list_cb);
 // Add clipboard connection list contents to end of system model
 // connection list
 // merge() merges the arg list into the list upon which merge() is
 // called leaving, the arg list empty.
 //con_list.merge(con_list_cb);
 // Snap connection end points to port or bend point
 SnapConnectionEndPointsAfterInitialConstruction();
 // Set flags
 SetModifiedFlag(TRUE); // set the doc. as having been modified
 to prompt user to save
 UpdateAllViews( NULL); // indicate that sys. should redraw.
} // DiagramEng (end)
```

CDiagramEngDoc::OnEditPaste() 函数从剪贴板对象“m_Clipboard”（稍后添加）中获取块列表“blk_list_cb”和连接列表“con_list_cb”，并将这些列表分别与相应的基于系统模型的列表“blk_list”和“con_list”合并。

前面使用的列表的“merge”操作将列表参数与“this”（即调用 merge 的对象）合并，并清空参数列表 [1]；也就是说，剪贴板列表与系统模型列表合并，前者被清空。合并完成后，会调用函数 SnapConnectionEndPointsAfterInitialConstruction()，因为在复制构造过程（稍后添加）中，基于 CConnection 的指针成员“m_pRefFromPort”、“m_pRefToPort”和“m_pRefFromPoint”被故意设置为 NULL（参见后文），因此，这些指针需要在底层块和连接列表建立后进行设置。这些指针被设置为 NULL 有两个原因：(1) 如果正在复制（使用 Edit/Copy）一个连接，且该连接附加到折点或端口，则副本不能引用其复制构造所源自的图表中的同一端口；(2) 如果正在剪切（使用 Edit/Cut）一个连接，且相关的折点或端口在剪切操作中未被选中（使用跟踪矩形），则这些指针不应引用任何端口或点，而应为 NULL。

## 29.3.2 添加 CClipboard 类声明和定义

前面提供的 OnEditCut()、OnEditCopy() 和 OnEditPaste() 函数都使用类型为 CClipboard 的剪贴板对象“m_Clipboard”，以列表形式存储编辑的选定内容，即块和连接。因此，需要向 DiagramEng 项目添加一个新类，操作方法是在 IDE 工作区窗格的 ClassView 选项卡中，右键单击最上方的名为“DiagramEng Classes”的节点。“Clipboard.h”头文件中所示的类声明包含构造函数、析构函数、列表删除函数、访问器方法以及两个成员变量：指向 CBlock 的指针列表“list<CBlock*> m_lstBlock”和指向 CConnection 的指针列表“list<CCConnection*> m_lstConnection”。

类成员方法可以通过工作区窗格或手动添加，如“Clipboard.cpp”源文件所示。开发者需要分别包含“Block.h”和“Signal.h”头文件，以获取 CBlock 和 CConnection 类的声明，如所示。

```cpp
// Clipboard.h: interface for the CClipboard class.
/////////////////////////////////////////////////////////////////////////////

#if !defined(AFX_CLIPBOARD_H__5210B53D_33D5_4DB0_8B84_E3B77278EB65B__INCLUDED_)
#define AFX_CLIPBOARD_H__5210B53D_33D5_4DB0_8B84_E3B77278EB65B__INCLUDED_

#if _MSC_VER > 1000
#pragma once
#endif // _MSC_VER > 1000

class CClipboard
{
public:
	// Constr./Dest.
	CClipboard();
	virtual ~CClipboard();

	// General Fns.
	void DeleteBlockList(void);
	void DeleteConnectionList(void);

	// Accessor Fns.
	list<CBlock*> &GetBlockList(void);
	list<CCConnection*> &GetConnectionList(void);

private:
	list<CBlock*> m_lstBlock; // list of ptrs-to-CBlock
	list<CCConnection*> m_lstConnection; // list of ptrs-to-CConnection
};

#endif // !defined(AFX_CLIPBOARD_H__5210B53D_33D5_4DB0_8B84_E3B77278EB65B__INCLUDED_)
```

```cpp
// Clipboard.cpp: implementation of the CClipboard class.
//
/////////////////////////////////////////////////////////////////////////////

#include "stdafx.h"
#include "DiagramEng.h"
#include "Block.h" // rqd. for CBlock objs.
#include "Signal.h" // rqd. for CConnection objs.
#include "Clipboard.h"

#ifdef _DEBUG
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#define new DEBUG_NEW
#endif

/////////////////////////////////////////////////////////////////////////////
// Construction/Destruction
/////////////////////////////////////////////////////////////////////////////

CClipboard::CClipboard()
{
// Do nothing for now
}

CClipboard::~CClipboard()
{
// Delete block list
DeleteBlockList();

// Delete connection list
DeleteConnectionList();
}

list<CBlock*> &CClipboard::GetBlockList()
{
return m_lstBlock;
}

list<CConnection*> &CClipboard::GetConnectionList()
{
// Return the connection list by reference
return m_lstConnection;
}

void CClipboard::DeleteBlockList()
{
list<CBlock*>::iterator it_blk;

// Delete block list
for(it_blk = m_lstBlock.begin(); it_blk != m_lstBlock.end();
it_blk++)
```

