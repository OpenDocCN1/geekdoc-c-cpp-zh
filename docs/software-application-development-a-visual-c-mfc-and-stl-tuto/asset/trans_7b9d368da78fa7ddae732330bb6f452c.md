

B.x = m_ptBlockPosition.x - h;
B.y = m_ptBlockPosition.y;
C.x = m_ptBlockPosition.x + d;
C.y = m_ptBlockPosition.y - length*0.5;
break;
case e_up: // vertex B pts. up
A.x = m_ptBlockPosition.x - length*0.5;
A.y = m_ptBlockPosition.y + d;
B.x = m_ptBlockPosition.x;
B.y = m_ptBlockPosition.y - h;
C.x = m_ptBlockPosition.x + length*0.5;
C.y = m_ptBlockPosition.y + d;
break;
case e_right: // vertex B pts. to the right
A.x = m_ptBlockPosition.x - d;
A.y = m_ptBlockPosition.y - length*0.5;
B.x = m_ptBlockPosition.x + h;
B.y = m_ptBlockPosition.y;
C.x = m_ptBlockPosition.x - d;
C.y = m_ptBlockPosition.y + length*0.5;
break;
case e_down: // vertex B pts. down
A.x = m_ptBlockPosition.x + length*0.5;
A.y = m_ptBlockPosition.y - d;
B.x = m_ptBlockPosition.x;
B.y = m_ptBlockPosition.y + h;
C.x = m_ptBlockPosition.x - length*0.5;
C.y = m_ptBlockPosition.y - d;
break;
default: // assign same values as for e_right assuming default
directly. vertex B pointing to the right.
A.x = m_ptBlockPosition.x - d;
A.y = m_ptBlockPosition.y - length*0.5;
B.x = m_ptBlockPosition.x + h;
B.y = m_ptBlockPosition.y;
C.x = m_ptBlockPosition.x - d;
C.y = m_ptBlockPosition.y + length*0.5;
break;
} // end switch

// Create a pen
CPen lpen(PS_SOLID, pen_width, pen_color);

// Set the new pen as the drawing obj.
CPen *pOldPen = pDC->SelectObject(&lpen);

// Draw the triangle (A to B to C)
pDC->MoveTo(A);
pDC->LineTo(B);
pDC->LineTo(C);
pDC->LineTo(A);

// Reset the prev. pen
pDC->SelectObject(pOldPen);
}

图 3.2 显示了一个表示增益块的等边三角形，其顶点为 A、B 和 C，其中顶点 B 指向块的定向方向：此处指向右侧。块的中心

![](img/6111abe16905abce988c6281cdf49178_99_0.png)

图 3.2 一个边长为 l 的三角形块，其中 h 是子三角形的斜边，对边长度为 d，底边长度为 l/2。

块的中心，记为 O，定义了块的位置 "m_ptBlockPosition"，被认为是三条边中垂线的交点。该三角形边长为 l，其中 h 是子三角形的斜边，对边长度为 d，底边长度为 l/2。代码中的 "length"、"d" 和 "h" 参数分别对应图 3.2 中的 l、d 和 h，其中 l 为默认块宽度，d = (l/2)tan(pi/6)，h = l/2 cos(pi/6)。

开发者还会注意到对 GetBlockDirection() 的调用，用于获取三角形块朝向的方向。因此，向 CBBlockShape 类添加一个新的公共常量成员函数，原型为：eBlockDirection CBBlockShape::GetBlockDirection(void) const。按如下方式编辑此函数。

```
eBlockDirection CBBlockShape::GetBlockDirection() const
{
    return m_eBlockDirection;
}
```

最后，在 CheckSystemModel() 调用之后，向 CDiagramEngDoc::ConstructBlock() 函数添加 UpdateAllViews(NULL) 调用。这将自动调用 CDiagramEngView::OnDraw()，进而调用 CSystemModel::DrawSystemModel() 来在调色板上绘制块。

## 3.4.5 自动分配块位置

要在调色板上自动放置块，需要块宽度 "m_dBlockWidth" 来设置块位置 "m_ptBlockPosition"。但是，由于变量 "m_dBlockWidth" 是 CBBlockShape 类的成员，而该类本身包含在 CBBlock 类中，因此在块自身构建之前无法获取它（这是一个“鸡生蛋蛋生鸡”的问题）。因此，需要在 CBBlockShape() 构造函数体中显式分配块宽度。

```
CBBlockShape::CBBlockShape(void)
{
    m_eBlockDirection = e_right;    // default direction is to the right.
    m_dBlockWidth = (GetDocumentGlobalFn()->GetDeltaLength())*2.0;
    m_dBlockHeight = m_dBlockWidth;
}
```

在此，先调用 GetDocumentGlobalFn()，再调用 GetDeltaLength()，以获取 CDiagramEngDoc 类的标准默认长度增量 "m_dDeltaLength"，用于衡量 GUI 元素和用户交互过程的大小。因此，向 CDiagramEngDoc 类添加一个名为 "m_dDeltaLength" 的私有双精度成员变量，并在 CDiagramEngDoc 构造函数中按如下方式初始化它。

```
CDiagramEngDoc::CDiagramEngDoc()
{
    // TODO: add one-time construction code here
    // DiagramEng (start)
    m_dDeltaLength = 50.0;
    // DiagramEng (end)
}
```

现在向 CDiagramEngDoc 类添加一个公共常量访问器方法，原型为 double CDiagramEngDoc::GetDeltaLength(void) const，并按如下方式编辑它，以简单返回该成员变量。

```
double CDiagramEngDoc::GetDeltaLength() const
{
    return m_dDeltaLength;
}
```

由于 GetDocumentGlobalFn() 返回一个指向 CDiagramEngDoc 的指针，在其上调用 GetDeltaLength() 函数，因此在 "Block.cpp" 文件顶部附近，将 "DiagramEngDoc.h" 头文件包含在 "SystemModel.h" 头文件包含之下，即 #include "DiagramEngDoc.h"。

最后，为了自动分配块位置，向 CDiagramEngDoc 类添加一个公共成员函数，原型为 void CDiagramEngDoc::AssignBlockPosition(CPoint &block_posn)，并按如下方式编辑代码。

```
void CDiagramEngDoc::AssignBlockPosition(CPoint &block_posn)
{
    int n_blocks;
    int n_blks_in_row = 10;
    double height = 2.0*m_dDeltaLength;
    double width = 2.0*m_dDeltaLength;
    double left_spacing = 0.2*width;
    double blk_spacing = 0.2*width;
    double top_spacing = 0.2*width;
    // Assign block posn
    n_blocks = GetBlockModel().GetBlockList().size();
    block_posn.x = left_spacing + (n_blocks%n_blks_in_row)*(width + blk_spacing) + 0.5*width; // CofM of block at width*0.5
    block_posn.y = top_spacing + (n_blocks/n_blks_in_row)*(width + blk_spacing) + 0.5*height; // CofM of block at height*0.5
}
```

应在所有需要它的块构建函数中以类似于在 ConstructConstantBlock() 函数中使用的方式进行此 AssignBlockPosition() 函数调用。

## 3.5 完成块构建

椭圆、矩形和三角形块形状类型分别用于绘制求和、常数和增益块。在前一节中，已完成常数块的构建；在此，块构建首先针对三角形增益块，然后针对椭圆求和块完成，接着是所有其余块。基本块形状可从调色板绘制，在下一节中，将显示详细的块图形。

### 3.5.1 构建增益块

要构建增益块，需要完成 CDiagramEngDoc::ConstructGainBlock() 函数，然后从 CDiagramEngDoc::ConstructBlock() 方法中调用它。此外，与前面介绍的常数块构建类似，需要一个新的三参数构造函数，其参数完全定义 CBlock 派生块。

首先，向 CDiagramEngDoc 类添加一个公共成员函数，原型为 void CDiagramEngDoc::ConstructGainBlock(void)，并按如下方式编辑该函数。

```
void CDiagramEngDoc::ConstructGainBlock()
{
    CPoint block_posn;
    //AfxMessageBox("\n CDiagramEngDoc::ConstructGainBlock()\n", MB_OK, 0);
    // Constructor args. for CBlock
    AssignBlockPosition(block_posn);
    // Constructor args. for CBlockShape
    EBlockShape e_block_shape = e_triangle;
    // Construct a new constant block
    //CBlock *p_block = new CGainBlock();
    CBlock *p_block = new CGainBlock(&GetSystemModel(), block_posn,
        e_block_shape);
    // Add the new block to the system model block list.
    GetSystemModel().GetBlockList().push_back(p_block);
}
```

现在，需要在 CDiagramEngDoc::ConstructBlock() 函数内的 switch 语句中调用 ConstructGainBlock()，方式与 ConstructConstantBlock() 类似：即，取消注释相应的代码行以允许调用。

最后，向 CGainBlock 类添加一个新构造函数，原型为 CGainBlock(CSystemModel *pParentSystemModel, CPoint blk_posn, EBlockShape e_blk_shape)，成员初始化为 CBlock(pParentSystemModel, blk_posn, e_blk_shape)。在构造函数中添加语句 SetBlockName("gain_block")，如下所示。

