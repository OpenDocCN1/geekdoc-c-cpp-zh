

## 34.3 改进

在项目设计阶段，并非所有实现复杂性都能被充分认识，随着开发的推进，出现了各种问题，表明可以在项目结构和软件功能方面进行改进。以下想法说明了软件可以如何改进。

### 34.3.1 面向对象分析与设计

多文档界面（MDI）应用程序的文档-视图架构涉及关键类 CWinApp、CMDIFrameWnd、CMDIChildWnd、CDocument 和 CView [1]，对于 DiagramEng 应用程序，它们分别对应类 CDiagramEngApp、CMainFrame、CChildFrame、CDiagramEngDoc 和 CDiagramEngView。CDocument 派生类 CDiagramEngDoc 然后包含了一个 CSystemModel 实例，保留了系统模型的所有数据。

#### 34.3.1.1 类层次结构

第3章展示了一个类层次结构图，显示了项目中类之间的关联关系（泛化和组合）。从图中可以清楚地看出，基类 CBlock 被派生类继承，但实际上只实例化 CBlock 派生对象；而不是基类对象。此外，CBlock 基类中将众多函数设为虚函数，以便由派生块类重写，即 AssignBlockOutputSignal()、BlockDlgWndParameterInput()、CopyBlockData()、DrawBlock()、OperateOnData()、ReadBlockDataFromFile()、ResetBlockData()、SetPortProperties() 和 WriteBlockDataToFile()。CBlock 类本应被设计为抽象数据类型（ADT），包含各种必须由派生块类重写的纯虚函数。更清晰的 CBlock 接口将使未来开发人员能够更有序地扩展层次结构。

此外，CDiagramEngDoc 类有一个成员变量 CSystemModel 对象 "m_SystemModel"。回过头来看，这本可以是一个指向 CSystemModel 的指针，因为指针可以提供更多灵活性，并且传递系统模型的地址会更高效。

此外，开发人员在第1章和第3章中会注意到，类关联关系涉及指针，这样相关类之间的连接可以被它们的实际对象实例所知。例如，CSystemModel 类包含一个指向 CBlock 的指针列表，记录模型中块的地址。CBlock 类有两个与关联相关的指向 CSystemModel 的指针："m_pParentSystemModel" 和 "m_pSubSystemModel"，分别记录块所属系统模型的地址和所包含子系统模型的地址（如果存在）。此外，CBlock 类包含指向 CPort 的指针向量，而 CPort 类有一个对其所在块（CBlock&）的引用，即 "m_rRefToBlock"，在 CPort 对象构造时初始化。

开发人员应仔细考虑如何以及何时使关联关系对相关对象可见或可知。如果在设计阶段没有完成这一点，那么在编码开始后可能需要对代码进行重大更改。例如，在项目后期将指向 CSystemModel 的指针 "m_pParentSystemModel" 放入 CBlock 类中，将涉及以下更改：

- 添加 CBlock 私有成员变量 "m_pParentSystemModel"
- 添加访问器函数 GetSystemModel() 以检索该变量
- 修改 CBlock 派生类构造函数，例如 CConstantBlock()
- 修改 CBlock 基类构造函数以初始化新变量
- 修改所有 CDiagramEngDoc::ConstructNameBlock() 函数
- 修改所有可能使用 GetDocumentGlobalFn() 间接获取系统模型的 CBlock 相关代码，改为直接使用 GetSystemModel() 检索，因为它将在 CBlock 类作用域中可见

开发人员可以从前面的列表中看到，带有新指针变量的对象构造方法自然更复杂，对现有代码的更改将众多且在设计阶段之后可能会出现问题。然而，在编码开始前精心设计的类层次结构最终将节省比在项目后期实施结构变更所需的必要修改更多的开发时间。

#### 34.3.1.2 检索文档地址

CView 派生类 CDiagramEngView 可以使用 CView::GetDocument() 成员方法检索 CDocument 派生类 CDiagramEngDoc 的地址。但是，在 CView 派生类之外，对文档的访问是通过全局函数 GetDocumentGlobalFn() 进行的：该函数的代码及伴随说明在第2章中介绍。关键特征是，该函数返回与活动子窗口关联的活动文档的地址。如果该函数返回文档列表中的第一个文档，而不是活动文档，那么在不同视图之间切换时（例如包含不同模型的视图），将返回错误的文档。

此外，开发人员将回忆起第20.5.4节中提到，输出块的数据可以使用 CView 派生类 COutputBlockView 的 DrawGraph() 函数以图表形式呈现。会调用 COutputBlockView 类的 GetDocument() 函数以获取要显示的正确基于系统模型的数据，即与输出块关联的数据。如果改为调用 GetDocumentGlobalFn() 并且存在多个文档，那么要显示的数据将是活动文档的数据，而不是与输出块的查看/绘图窗口关联的文档，更改活动文档状态将导致错误的图形输出。

因此，开发人员在使用函数检索文档地址时应非常小心：在 CView 派生类内部调用 GetDocument() 应该就足够了，但在 CView 派生类之外，必须小心获取适当的（活动但不是第一个）文档。在 DiagramEng 项目中，GetDocumentGlobalFn() 的调用被多次进行：有时这是不可避免的，但如果使用指针访问层次结构中更高层的类，那么数据访问不必从顶部（CDiagramEngDoc）向下进行，而可以从底部向上（例如，CBlock）进行，而不依赖全局函数（参见第34.3.1.1节中的第六点）。

### 34.3.2 添加类

第3章展示了如何将 Win32 控制台应用程序 ControlEng 与 Visual C++ DiagramEng 应用程序合并。虽然 ControlEng 应用程序有一个目的，即它代表了组织用户定义类型的初始类层次结构，但该结构不需要直接移植到 DiagramEng 应用程序中。更好的做是在需要时手动将类添加到 DiagramEng 应用程序中，从而为每个类自动生成单独的源文件和头文件，分别包含定义和声明。这将为选择扩展软件的开发人员提供更好的代码局部性和基于文件的组织结构。

### 34.3.3 不必要的功能

块库对话框窗口（IDD_BLOCKLIBDLG）最初用于同时向模型添加多个块。但是，带有表示应用程序中所有块的按钮的常用块工具栏，以及后来的树视图控件，允许用户非常轻松地向系统模型添加块：事实上，基于工具栏的方法是最有效的。因此，块库对话框资源和可能的树视图控件可能可以从开发中省略。鉴于常用块工具栏的存在，树视图控件可以用于不同的功能，例如，它可以用于选择用于链接块的连接对象类型：直线、样条曲线或带有集成拐点的连接。

此外，某些控件无法操作，其他控件会导致默认功能，并且目前有四个块没有可用的 OperateOnData() 函数。这些非功能性项目可以被删除、禁用，或者至少完成一个功能性目的（时间允许的情况下）。各种枚举类型值也是冗余的，可能可以删除，例如，EBlockDirection 有两个字段，“e_up”和“e_down”，目前未使用，但可能在后期使用。

### 34.3.4 命名约定

项目开始时最初使用了一种命名约定，但随着复杂性的增加，显然需要一种更严格、更一致的方法。表34.1中显示的命名约定在组织大量变量时可能对开发人员有益：类成员变量应以前缀“m_”开头，局部变量应以类似方式命名，但不带“m_”前缀。

但是，在特定情况下，如果变量名称有些长，例如“m_y_dot_at_t_minus_h”，表示 y_，则类型可能可以从上下文中辨别，并且由于潜在的混淆，可以省略其显式指示：例如，“m_y_dot_at_t_minus_h”可能被错误地解释为导数 dy_，而不是 double 类型的值。此外，如果代码是从其他来源移植的，就像 Press 等人 [2] 的牛顿方法求解器一样，那么为了与原始来源保持清晰，某些变量名应保持不变并放在一个特殊类中来包含它们，例如位于 cNewtonMethod 类中的“fvec” double 向量。

### 34.3.5 成员变量和常量访问器方法

在整个开发过程中，类中会添加成员变量，并使用访问器方法来检索和设置它们的值。检索方法应设为常量，因为它们不应

| 类型 | 约定 | 示例 |
|---|---|---|
| 布尔型 | m_b | m_bChkBoxConsBlock |
| 控件 | m_ctl | m_ctlFontList |
| CPoint | m_pt | m_ptPosition |
| CString | m_str | m_strConsValue |
| 双精度浮点型 | m_d | m_dConsMatrix |
| 枚举型 | m_e | m_eBlockDirection |
| Float* | m_f | m_fValue |
| 整型 | m_i | m_iNrows |
| 列表 | m_lst | m_lstBlock |
| 对象或实例 | m_o 或 m_ | m_oSystemModel |
| 指针 | m_p | m_pParentSystemModel |
| 引用 | m_r | m_rRefToBlock |
| 向量 | m_vec | m_vecInputPorts |
| 窗口 | m_wnd | m_wndToolBar |

* 为提高计算精度，float 类型的值已更改为 double 类型。

