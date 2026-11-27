

```
for (i=0; i<n; i++)
{
    sMsgTemp.Format( " %1f", v[i] );
    sMsg += sMsgTemp;
}
sMsgTemp.Format( "\n\n" );
sMsg += sMsgTemp;
// Display vector
AfxMessageBox( sMsg, MB_OK, 0 );
} // DebugEx (end)
```

## D.4 使用调试器

既然已构建好 DebugEx 对话框应用程序，便可以对其进行实验以引发错误的程序行为，并使用调试器来定位有问题的代码行。将要探索的调试器功能包括（1）断点、（2）变量和监视窗口、（3）调用堆栈窗口、（4）编辑并继续、以及（5）内存泄漏检测。

### D.4.1 断点

断点是代码中基于行的位置，执行在此处暂停，以便开发者进行下一步调试操作，例如单步跳过或进入函数。要设置断点，用户可以将光标放在感兴趣的代码行上，然后按下生成迷你工具栏（Build MiniBar）上的“插入/删除断点”按钮（手形图标），断点由（红色）点表示，如图 D.4a 所示；或者选择“编辑/断点”，这将调用图 D.4b 所示的对话框。（开发者会注意到，此处已移除调试工具栏以方便操作；这是为了在显示屏幕输出时节省空间。）

### D.4.2 变量和监视窗口

设置好断点后，用户可以单击“开始”（F5）在调试器中运行程序；随后将调出等待用户输入的对话框窗口（图 D.3a）。如果用户随后单击“数据”按钮，试图将类成员变量 "m_iCount" 从 "0" 递增到 "1"，则执行将在第 203 行暂停，此时即将执行 "m_iCount++" 递增操作，如图 D.5a 中的（黄色）箭头所示。开发者随后可以在屏幕右下角显示的监视窗口的“名称”字段中输入感兴趣的变量名，例如 "m_iCount"，并将观察到此时该变量为 "0"（在递增之前），这可以在屏幕左下角的变量窗口中得到确认。
如果用户再次按下“开始”（F5）（执行第 203 行），DebugEx 对话框窗口将重新出现，显示 "m_iCount" 变量已递增至值 "1"，如图 D.5b 中“数据”按钮下方的文本框所示。
再次单击“数据”按钮，从而调用事件处理函数 CDebugExDlg::OnDebugExDlgBtnData()，将导致程序第二次在断点位置暂停，如图 D.5c 所示。开发者将注意到 "m_iCount" 现在的值为 "1"（在递增之前），这在变量窗口和监视窗口中均有显示；红色颜色（屏幕上可观察到）表示变量的值已更改（从 "0" 变为 "1"）。
开发者将注意到图 D.5d 所示变量窗口变量列表中高亮显示的 "this" 指针。"this" 指针是一个保存被调用函数的对象地址的变量，在此例中为 CDebugExDlg 对象。在列表中，可以看到 CDebugExDlg 类的成员变量，特别是 "m_iCount" 和 "m_strData"，以及其他与对话框相关的变量 "m_iDelete"、"m_strMemory"、"m_iSize" 和 "m_strOverwrite"，并且 CDebugExDlg 的基类是 CDialog。

![](img/6111abe16905abce988c6281cdf49178_1141_0.png)

![](img/6111abe16905abce988c6281cdf49178_1141_1.png)

图 D.4 (a) 在“DebugExDlg.cpp”第 203 行设置的断点，此时“m_iCount”发生变化。（b）显示“DebugExDlg.cpp”第 203 行现有断点的断点对话框窗口。

若要快速获取变量信息，可将鼠标光标悬停在感兴趣的变量上，DataTips 窗口将显示其值。此外，如果用户在变量或表达式上右键单击，从而调用上下文菜单，并选择“快速监视”，则将出现快速监视对话框窗口，显示变量或表达式的名称和值，如图 D.5e 所示。

如果用户再次单击“开始”（F5），DebugEx 对话框窗口将重新出现，显示新递增后的“m_iCount”值等于“2”。单击“确定”或“取消”将结束程序执行。

### D.4.3 调用堆栈窗口

调用堆栈窗口显示在图 D.5a、c 和 d 的屏幕上部，显示导致当前（最上层）函数被调用的控制流。开发者可能希望按如下粗体所示编辑 CDebugExDlg::OnDebugExDlgBtnOverride() 函数，以故意覆盖长度为“m_iSize”的“v”双精度型向量/数组的末尾：

![](img/6111abe16905abce988c6281cdf49178_1142_0.png)

![](img/6111abe16905abce988c6281cdf49178_1142_1.png)

图 D.5 (a) 程序在断点处暂停执行：“m_iCount”在变量窗口（左侧）和监视窗口（右侧）中均为“0”。（b）显示“m_iCount”从“0”递增到“1”后的更新值的 DebugEx 对话框窗口。

![](img/6111abe16905abce988c6281cdf49178_1143_0.png)

(c)

![](img/6111abe16905abce988c6281cdf49178_1143_1.png)

(d)

图 D.5（续） (c) 程序在断点处暂停执行："m_iCount" 为 "1"。（d）持有当前对象地址的 "this" 指针，所有 CDebugExDlg 整型和 CString 成员变量均可见。

![](img/6111abe16905abce988c6281cdf49178_1144_0.png)

**图 D.5（续）** (e) 显示感兴趣的 "m_iCount" 变量名称和值的快速监视对话框窗口。

```
void CDebugExDlg::OnDebugExDlgBtnOverwrite()
{
    // TODO: Add your control notification handler code here

    // DebugEx (start)
    int i;
    double *v = NULL;

    // Msg
    AfxMessageBox( "\n CDebugExDlg::OnDebugExDlgBtnOverwrite() \n", MB_OK, 0 );

    // MEMORY NEW
    v = new double [m_iSize];

    // Overwrite end of array
    for( i=0; i< (m_iSize+10); i++ )
    {
        for( i=0; i< m_iSize; i++ )
        {
            v[i] = i;
        }
    }

    PrintVector( v, m_iSize );

    // MEMORY DELETE
    delete [ ] v;

    // DebugEx (end)
}
```

重新生成并再次运行 DebugEx 应用程序后，熟悉的对话框（图 D.3a）将出现，然后单击“覆盖”按钮将调用前一个函数。实际上，`PrintVector()` 函数也会被调用以打印向量的内容，但不久之后，将显示以下消息："DAMAGE: after Normal block (#80) at 0x004211A0"（图 D.6）。

如果开发者选择不插入断点，而是再次运行代码，但这次在调试器中运行，然后单击“重试”按钮（图 D.6）来调试应用程序，则可以观察到图 D.7 中的调用堆栈；单击可识别的 `CDebugExDlg::OnDebugExDlgBtnOverwrite()` 函数将带领开发者转到检测到问题的行（但不一定是问题发生的行），表明 "v" 数据结构存在问题。

![](img/6111abe16905abce988c6281cdf49178_1145_0.png)

图 D.6 运行错误代码时显示的错误消息，其中地址“0x004211A0”值得关注。

![](img/6111abe16905abce988c6281cdf49178_1145_1.png)

图 D.7 在调用堆栈窗口中选择 CDebugExDlg::OnDebugExDlgBtnOverwrite() 函数，将用户带到检测到问题的行。

顺便提一下，变量和监视窗口中高亮显示的“v”的地址“0x004211a0”，即之前错误对话框（图 D.6）中显示的地址。

现在，已知“v”向量存在问题，开发者可以在分配内存的行上设置断点，然后单步跳过（F10）连续的代码行，检查循环迭代次数与数组大小。图 D.8 指出了问题：经过连续单步执行后，循环计数器“i”的值为“10”，如变量窗口和监视窗口所示，但数组大小“m_iSize”为“10”；因此，循环已递增超过数组的最后一个元素“v[9]”。在这里，问题很明显，但在更复杂的代码中，用于指定数组偏移量的索引值可能通过表达式来计算，在某些情况下，该值可能超出数组范围。

然而，如果开发者不耐烦且不想遍历整个循环，而是想跳到右花括号后面的那一行，则可以将鼠标光标放在这一行上，并

