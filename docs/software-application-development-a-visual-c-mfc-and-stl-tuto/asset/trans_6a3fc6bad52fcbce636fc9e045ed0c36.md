

![](img/6111abe16905abce988c6281cdf49178_979_0.png)

图 29.7. 移动图表模型并撤销该操作，展示元素级移动逆转：(a) 选定的图表，(b) 移动后的图表，(c–e) 撤销折点移动，(f–j) 撤销块移动。在撤销操作中，连接器保持附着于折点和块端口（符合预期）。

## 29.5 摘要

编辑菜单允许软件用户执行以下操作：撤销、重做、剪切、复制、粘贴、删除分组项目、全选和添加多个块。选择所有图表模型内容涉及将 OnEditSelectAll() 方法添加到 CDiagramEngDoc 类中，在该方法中调用 CSystemModel 类的 DetermineDiagramCoordinateExtrema() 和 DetermineDiagramCoordinateMinima() 方法以确定基于图表的极值伪 CPoint 值。CDiagramEngDoc 类的 ResetSelectAll() 方法由 CDiagramEngView::OnButtonDown() 或 CDiagramEngDoc::OnInitTrackMultipleItems() 调用，以取消全选操作。

剪切、复制和粘贴操作通过 CDiagramEngDoc 类的 OnEditCut()、OnEditCopy() 和 OnEditPaste() 事件处理函数实现，在前两个方法中，会制作图表实体的副本，而在后一个方法中，驻留在 CDiagramEngDoc 类中的 CClipboard 对象“m_Clipboard”的块（“CBlock*”）和连接（“list<CConnection*>”）列表将与底层系统模型合并。

块的复制通过使用虚拟 CBlock 函数 CopyBlockData() 启动，根据相关块的派生运行时类型，会调用正确的块复制构造函数。CConnection 对象的复制直接使用类复制构造函数完成。主要 DiagramEng 类（CBlock、CBlockShape、CConnection、CPort 以及 CBlock 派生的块类）均添加了复制构造函数，其一般形式为 CTypeName::CTypeName(const CTypeName &obj)，其中“CTypeName”和“obj”分别指用户定义的类型和对象，如果适用，应对基类进行成员初始化。

编辑操作的撤销（编辑/撤销）和重做（编辑/重做）由 CDiagramEngDoc 类的 OnEditUndo() 和 OnEditRedo() 事件处理函数启动，涉及创建系统模型指针列表（“list<CSystemModel*> m_lstSystemModel”）以及保存或从列表中检索系统模型地址。模型存储通过重写虚拟 CDocument::SetModifiedFlag() 函数执行，该函数链接到基类版本，并调用 SaveSystemModelToList() 方法，该方法使用 CSystemModel 复制构造函数复制模型，并将其地址添加到列表中。CSystemModel 类还添加了形式为 CTypeName &CTypeName::operator = (const CTypeName &obj) 的赋值运算符，并在撤销和重做函数中使用，其中从系统模型列表“m_lstSystemModel”检索的地址被解引用以访问系统模型，然后将其赋值给系统模型成员对象“m_SystemModel”（属于 CDiagramEngDoc）。最后，CDiagramEngView 用户界面更新函数 OnUpdateEditUndo() 和 OnUpdateEditRedo() 用于根据列表索引“m_IndexSystemModel”的值启用或禁用相应的编辑菜单项。

## 参考文献

- 1. C++ 参考，http://www.cppreference.com/wiki/，（访问于 2010 年）。
- 2. Microsoft 开发者网络库 Visual Studio 6.0，Microsoft® Visual Studio™ 6.0 开发系统，Microsoft 公司，1998 年。

## 30 注释

### 30.1 简介

在项目开发的当前阶段，用户可以在由块及其相邻连接组成的调色板上绘制模型图，其中块图形指示正在使用的块类型。然而，如果没有描述（例如）自变量和因变量、信号形式、数学表达式、反馈回路以及添加说明性细节的常规注释的注释，就很难判断底层图表代表什么。因此，需要注释，并且应以最通用的形式在系统模型级别进行注释，而不是与特定图表实体（例如块或连接）关联。存储在 CSystemModel 类中的注释对象也可能有助于更轻松的数据管理，因为此时，更改只需针对 CSystemModel 类方法进行，而无需针对众多其他图表实体类（例如 CConnection 和基于 CBlock 的类）进行更改。

需要向项目添加新类、成员方法和变量，以允许用户输入描述模型的信息。CAnnotation 类与 CAnnotationDialog 类协同工作，通过对话框窗口实现以描述为中心的用户输入，这似乎是合适的，CSystemModel 类随后可以包含指向 CAnnotation 的指针列表，即“list<CAnnotation*> m_lstAnnotation”，以保存模型的所有注释实例。需要解决的主题（最终将涉及对现有代码进行各种更改或添加）列于以下各节，具体详情将在后续章节中提供：

- 1. 向项目添加 CAnnotation 类。
- 2. 向项目添加注释对话框窗口。
- 3. 向系统模型添加注释。
- 4. 删除注释。
- 5. 移动注释。
- 6. 基于“查看”菜单的操作。
- 7. 基于“格式”菜单的操作。
- 8. 基于“编辑”菜单的操作。
- 9. CAnnotation 类的序列化。

### 30.2 向项目添加 CAnnotation 类

注释本质上是描述系统模型实体的字符串，其最基本形式包括字符串内容、字体、样式、大小、颜色和位置等属性。因此，在工作区窗格的 ClassView 选项卡中右键单击“DiagramEng 类”并选择“新建类”，向项目添加新的通用类。添加以下类声明中所示的私有成员变量，用于表示注释实例，即整数变量“m_iSize”、CPoint 变量“m_ptPosition”以及 CString 变量“m_strAnnotation”、“m_strColor”、“m_strFont”和“m_strStyle”。此外，添加公共访问器方法，其声明和定义列于以下各节。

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

