

## 图 14-2 缩略图

![](img/27813df55b86de1947bd9777af9951a0_182_0.png)

![](img/27813df55b86de1947bd9777af9951a0_182_1.png)

![](img/27813df55b86de1947bd9777af9951a0_182_2.png)

Quartz 提供了一系列函数，可用于获取 PDF 元数据中各项的单独值。你使用函数 CGPDFObjectGetValue，传入一个 CGPDFObjectRef、一个 PDF 对象类型（CGPDFObjectTypeBoolean、CGPDFObjectTypeInteger 等等）以及用于存储值的空间。返回时，存储空间会被填充为该值。

还有许多其他函数可用于遍历 PDF 文件的层次结构，以访问各个节点及其子节点。例如，CGPDFArray 函数（CGPDFArrayGetBoolean、CGPDFArrayGetDictionary、CGPDFArrayGetInteger 等等）可让你访问值数组以检索特定类型的值。你可以通过阅读 PDF 规范了解如何使用这些函数的更多信息。

## 解析 PDF 内容

PDF 内容流包含运算符，用于标记 PDF 内容流中可能与你的应用相关的部分。运算符要么标记单个点，要么标记一个序列。运算符指定为带有关联属性列表或对象的标记。标记指定点或内容序列表示的内容。属性列表是一个字典，包含 PDF 内容创建者指定的键值对。当你解析 PDF 内容流时，你的应用会查找任何感兴趣的标记，检查与标记关联的标记、属性列表或对象，然后执行任何适当的后续处理。有关 PDF 运算符的完整列表，请参阅 PDF 参考。

你使用 CGPDFScanner 对象（CGPDFScannerRef 数据类型）来解析 PDF 内容流。CGPDFScanner 对象会为流中你已注册回调的任何运算符调用回调。

要解析内容流，请执行以下各节中描述的任务：

- 1. “为运算符编写回调”（第 184 页）。你只需为想要处理的运算符编写回调。
- 2. “创建并设置运算符表”（第 185 页）。
- 3. “打开 PDF 文档”（第 185 页）。
- 4. “扫描每页的内容流”（第 186 页）。

在适当的时候，你需要确保释放扫描器、内容流和运算符表。

以下各节展示了如何解析内容流以查找标记内容运算符（参见表 14-1）。标记内容运算符仅代表 PDF 内容中使用的一部分 PDF 运算符。当你编写自己的代码时，会查找适合你的应用的 PDF 运算符。

## 表 14-1 标记内容运算符代表你可以解析的一些 PDF 运算符

| 运算符 | 说明 |
|---|---|
| MP | 一个带有关联标记的标记点。 |
| DP | 一个带有关联标记以及属性列表或对象的标记点。 |
| BMC | 标记标记内容序列的开始（开始标记内容），并与标记序列结束的 EMC 标记配对。带有关联标记。 |
| BDC | 标记标记内容序列的开始，并与标记序列结束的 EMC 标记配对。带有关联标记以及属性列表或对象。 |
| EMC | 标记以 BMC 或 BDC 标记开始的标记内容序列的结束（结束标记内容）。此运算符没有关联标记。 |

## 为运算符编写回调

当 Quartz 为 PDF 运算符调用你的回调时，它会传入一个 CGPDFScanner 对象和一个指向回调所需任何信息的指针。通常，你的回调会检索与运算符关联的任何项目。例如，清单 14-2 中所示的 MP 运算符回调会调用函数 CGPDFScannerPopName，从堆栈中检索与运算符关联的字符串。如果清单中的代码成功从扫描器堆栈检索到名称，则会打印该名称。

Quartz 提供了一组 CGPDFScannerPop 函数，用于检索对象、布尔值、名称、数字、字符串、数组、字典和流。每个函数都返回一个布尔值，以指示项目是否成功检索。

## 清单 14-2 MP 运算符的回调

```
static void
op_MP (CGPDFScannerRef s, void *info)
{
    const char *name;

    if ((CGPDFScannerPopName(s, &name)))
        return;

    printf("MP /%s\n", name);
```

## 创建并设置运算符表

CGPDFOperatorTable 对象存储你编写的 PDF 运算符回调函数。函数 CGPDFOperatorTableCreate 创建一个运算符表，如清单 14-3 所示。创建运算符表后，你会为要添加到表中的每个回调调用函数 CGPDFOperatorTableSetCallback。你传入表、指定 PDF 运算符的字符串，以及指向你编写的用于处理该运算符的回调函数的指针。你可以随意命名回调。只需确保传递给函数 CGPDFOperatorTableSetCallback 的回调名称没有拼写错误即可。

清单 14-3 中的代码为表 14-1（第 184 页）中列出的每个标记内容运算符设置回调。你的应用只会为感兴趣的运算符设置回调。PDF 运算符字符串在 Adobe 的 PDF 参考中定义。

## 清单 14-3 为运算符表设置回调

```
CGPDFOperatorTableRef myTable;
myTable = CGPDFOperatorTableCreate();
CGPDFOperatorTableSetCallback (myTable, "MP", &op_MP);
CGPDFOperatorTableSetCallback (myTable, "DP", &op_DP);
CGPDFOperatorTableSetCallback (myTable, "BMC", &op_BMC);
CGPDFOperatorTableSetCallback (myTable, "BDC", &op_BDC);
CGPDFOperatorTableSetCallback (myTable, "EMC", &op_EMC);
```

## 打开 PDF 文档

在扫描 PDF 文档的内容之前，你需要先打开它。清单 14-4 显示了一个代码片段，该片段从代码提供的 URL 创建一个 CGPDFDocument 对象。请注意，该清单是一个代码片段，因此并未声明所有变量。每行带编号代码的详细说明将在清单之后给出。

## 清单 14-4 从 URL 打开 PDF 文档

```
CGPDFDocumentRef myDocument;
myDocument = CGPDFDocumentCreateWithURL(url); // 1
if (myDocument == NULL) { // 2
    error ("Cannot open '%s'.", filename);
    CFRelease (url);
    return EXIT_FAILURE;
}
CFRelease (url);
if (CGPDFDocumentIsEncrypted (myDocument)) { // 3
    if (!CGPDFDocumentUnlockWithPassword (myDocument, "")) {
        printf ("Enter password: ");
        fflush (stdout);
        password = fgets(buffer, sizeof(buffer), stdin);
        if (password == NULL) {
            buffer[strlen(buffer) - 1] = '\0';
            if (!CGPDFDocumentUnlockWithPassword (myDocument, password)) {
                error("invalid password.");
            }
        }
    }
    if ( !CGPDFDocumentIsUnlocked( myDocument ) ) {
        error("can't unlock %s", filename);
        CGPDFDocumentRelease(myDocument);
        return EXIT_FAILURE;
    }
    if ( CGPDFDocumentGetNumberOfPages( myDocument ) == 0 ) {
        CGPDFDocumentRelease(myDocument);
        return EXIT_FAILURE;
    }
```

代码的作用如下：

- 1. 从代码提供的 URL 创建一个 CGPDFDocument 对象。
- 2. 检查是否已创建 CGPDFDocument 对象。如果没有，代码将退出，因为没有文档继续下去也没有意义。
- 3. 检查文档是否加密。如果文档加密，代码会尝试使用空密码打开它。如果失败，代码会要求用户输入密码，并尝试使用该密码解锁文档。
- 4. 检查文档是否已解锁。如果未解锁，代码将退出。
- 5. 检查文档是否至少包含一页。否则，代码将退出。

## 扫描每页的内容流

清单 14-5 中的代码片段扫描文档中的每一页。当扫描器遇到你已为其注册回调的 PDF 运算符之一时，Quartz 会调用你的回调。每行带编号代码的详细说明将在清单之后给出。

## 清单 14-5 扫描文档的每一页

```
int k;
CGPDFPageRef myPage;
CGPDFScannerRef myScanner;
CGPDFContentStreamRef myContentStream;

numOfPages = CGPDFDocumentGetNumberOfPages (myDocument); // 1
for (k = 0; k < numOfPages; k++) { // 2
    myPage = CGPDFDocumentGetPage (myDocument, k + 1 ); // 3
    myContentStream = CGPDFContentStreamCreateWithPage (myPage); // 4
    myScanner = CGPDFScannerCreate (myContentStream, myTable, NULL); // 5
    CGPDFScannerScan (myScanner); // 6
    CGPDFPageRelease (myPage); // 7
    CGPDFScannerRelease (myScanner); // 8
    CGPDFContentStreamRelease (myContentStream); // 9
} // 9
CGPDFOperatorTableRelease(myTable); // 10
```

