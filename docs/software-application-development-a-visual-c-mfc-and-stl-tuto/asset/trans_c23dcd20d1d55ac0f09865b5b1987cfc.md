

```cpp
// Create a new system model using the class member m_SystemModel and
// the copy constructor
pSystemModel = new CSystemModel(m_SystemModel);

// Put address of the newly created system model at the back of
m_lstSystemModel.push_back(pSystemModel);

// If list too big delete the first element and take it off the list
...

// Adjust index
...

// Adjust Undo/Redo flags
...
}
```

## 30.9.2.2 增强 CSystemModel 拷贝构造函数

CSystemModel 拷贝构造函数在 SaveSystemModelToList() 中用于复制当前（激活的）系统模型 "m_SystemModel"，并返回其地址，类型为指向 CSystemModel 的指针，以存储在列表 "m_lstSystemModel" 中。因此，按以下所示用粗体增强 CSystemModel 拷贝构造函数，添加 CAnnotation 特定细节（省略号 ("...") 表示未更改、省略的代码）。

```cpp
CSystemModel::CSystemModel(const CSystemModel &sm)
{
    int i = 0;

    int ncols = 0;
    int *tour_vec_copy = NULL;
    CAnnotation *pAn = NULL;
    CBlock *pBlock = NULL;
    CConnection *pCon = NULL;
    list<CAnnotation*>::const_iterator it_an;
    list<CBlock*>::const_iterator it_blk;
    list<CConnection*>::const_iterator it_con;
    list<int*>::const_iterator it_tr;

    // INTEGER DATA
    ...

    // DOUBLE DATA
    ...

    // CString DATA
    ...

    // LIST DATA
    // Copy Block List
    ...

    // Copy Connection List
    ...

    // Copy Source Loop Tour List
    ...

    // Copy Source Output Tour List
    ...

    // Copy Annotation List
```

```cpp
const list<CAnnotation*> *plstAnnotation =
    sm.GetAnnotationListCopy();
for(it_an = (*plstAnnotation).begin(); it_an != (*plstAnnotation).
    end(); it_an++)
{
    pAn = new CAnnotation(**it_an);
    m_lstAnnotation.push_back(pAn);
}
}
```

开发者会注意到前面给出的拷贝构造函数中调用了 GetAnnotationListCopy()；此访问器函数获取注释列表的地址，然后将其赋给指向 CAnnotation 指针的常量列表的指针，即 "const list<CAnnotation*> *plstAnnotation"。因此，向 CSystemModel 类添加一个公共成员函数，原型为 const list<CAnnotation*> *CSystemModel::GetAnnotationListCopy() const，并按所示进行编辑。

```cpp
const list<CAnnotation*> *CSystemModel::GetAnnotationListCopy() const
{
    // For the fn. to be const, a pointer-to-const type is returned.
    return &m_lstAnnotation;
}
```

该函数必然是常量函数，以满足传递给拷贝构造函数的传入 "sm" 参数的常量性质，因此返回的注释列表地址 "&m_lstAnnotation" 也必须是常量，这由访问器方法的返回类型反映出来："const list<CAnnotation*> *"。检索到的注释列表将被遍历，并使用 CAnnotation 拷贝构造函数创建新的 CAnnotation 对象，迭代器 "it_an" 将被解引用一次以访问指向 CAnnotation 的指针，然后再解引用第二次以访问 CAnnotation 对象，该对象最终作为指向常量 CAnnotation 对象的引用传递给拷贝构造函数。存储在 "pAn" 中的新注释对象的地址随后被添加到正在构建的 CSystemModel 对象的成员列表 "m_lstAnnotation" 中。

## 30.9.2.3 增强 CSystemModel 赋值运算符

CSystemModel 赋值运算符 CSystemModel::operator=() 在 CDiagramEngDoc 编辑函数 OnEditUndo() 和 OnEditRedo() 中都用于将列表 "m_lstSystemModel" 中的系统模型赋值给当前（激活的）模型 "m_SystemModel"，即 "m_SystemModel.operator=(*pSysModel)"，其中 "pSysModel" 是列表中系统模型的地址。赋值运算符应以类似于拷贝构造函数的方式增强，如以下粗体所示。

```cpp
CSystemModel &CSystemModel::operator=(const CSystemModel &sm)
{
    int i = 0;
    int ncols = 0;
    int *tour_vec_copy = NULL;
    CAnnotation *pAn = NULL;
    CBlock *pBlock = NULL;
    CConnection *pCon = NULL;
    list<CAnnotation*>::const_iterator it_an;
    list<CBlock*>::const_iterator it_blk;
    list<CConnection*>::const_iterator it_con;
    list<int*>::const_iterator it_tr;
```

```cpp
// CHECK FOR SELF-ASSIGNMENT
if(this == &sm) // if the address of the current object,
{
    // this is the address of the incoming obj.
    return *this; // deref the "this" pointer to return the obj.
}

// DELETE SYSTEM MODEL LISTS
DeleteBlockList(); // Delete block list
DeleteConnectionList(); // Delete connection list
DeleteSourceOutputLoopLists(); // Delete source-to-output-block and source-to-loop-repeated-block lists
DeleteAnnotationList(); // Delete annotation list

// INTEGER DATA
..

// DOUBLE DATA
..

// CString DATA
..

// LIST DATA
..

// Copy Annotation List
const list<CAnnotation*> *plstAnnotation =
sm.GetAnnotationListCopy();

for(it_an = (*plstAnnotation).begin(); it_an != (*plstAnnotation).
end(); it_an++)
{
    pAn = new CAnnotation(**it_an);
    m_lstAnnotation.push_back(pAn);
}

// RETURN THE CURRENT OBJECT
return *this; // deref the "this" pointer to return the underlying obj.
}
```

开发者会注意到，首先通过调用 DeleteAnnotationList() 删除底层注释列表。然后，检索传入系统模型对象 "sm" 的注释列表并对其进行遍历，创建新的 CAnnotation 对象并将其添加到底层系统模型对象的注释列表 "m_lstAnnotation" 中。

## 30.10 CAnnotation 类的序列化

前一章讨论了 DiagramEng 应用程序所需的序列化（保存）和反序列化（恢复），涉及 CSystemModel 类及其包含的类，包括 CBlock、CBlockShape、CConnection、CPort 以及派生的 CBlock 类。主要的 DiagramEng 类 CDiagramEngApp、CDiagramEngDoc 和 CDiagramEngView，以及基于瞬态连接的 CSignal 数据不需要序列化。然而，现在既然

| 数据类型 | 成员变量 | 描述 |
| --- | --- | --- |
| int | m_iSize | 文本大小 |
| int | m_ptPosition.x | 注释位置 x 坐标 |
| int | m_ptPosition.y | 注释位置 y 坐标 |
| int | m_szOutputTextSize.cx | 输出文本宽度 |
| int | m_szOutputTextSize.cy | 输出文本高度 |
| CFont | m_AnnotationFont | 注释字体 |
| CString | m_strAnnotation | 注释字符串标识符 |
| CString | m_strColor | 颜色：红色、绿色、蓝色、黑色 |
| CString | m_strFont | 字体字符串标识符 |
| CString | m_strStyle | 样式：常规、斜体、粗体、粗斜体 |

CAnnotation 类已添加到项目中，注释列表 "m_lstAnnotation" 存储在 CSystemModel 类中，以序列化为中心的代码需要在各个位置进行增强。实现主题如下：

- 1. CAnnotation 类序列化
- 2. CSystemModel 类序列化
- 3. 增强文件打开方法

### 30.10.1 CAnnotation 类序列化

CAnnotation 类有八个成员变量，其中一些如表 30.5 所示需要序列化：CFont 变量 "m_AnnotationFont" 不需要序列化，因为可以通过调用 CreateAnnotationFont() 函数从其他变量重建，其中成员变量作为引用参数传递。CPoint 和 CSize 变量 "m_ptPosition" 和 "m_szOutputTextSize" 分别使用其 (x, y) 或 (cx, cy) 分量整数数据进行保存和恢复，如所示。

### 30.10.1.1 CAnnotation::WriteAnnotationDataToFile()

CAnnotation::WriteAnnotationDataToFile() 方法的职责是将序列化数据写入输出文件流 "ofstream" 对象（以下记为 "fout"；其工作方式与现有数据写入函数类似，先写入标识符 "annotation"，然后写入成员变量值。

- 1. 向 CAnnotation 类添加一个公共成员函数，原型为 void CAnnotation::WriteAnnotationDataToFile(ofstream &fout)，并按所示进行编辑。

```cpp
void CAnnotation::WriteAnnotationDataToFile(ofstream &fout)
{
    char strVar[L_FILE_IO_STR]; // char array used with fout
    // Write CAnnotation member data to file.
    strcpy(strVar, "annotation");
    fout << strVar << endl;
}
```

