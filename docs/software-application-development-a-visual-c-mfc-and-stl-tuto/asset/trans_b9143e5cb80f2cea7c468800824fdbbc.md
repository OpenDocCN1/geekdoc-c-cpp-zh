

```cpp
void CSumBlock::BlockDlgWndParameterInput()
{
    int n_inputs = 0; // number of input ports
    CString sMsg; // string to be displayed
    CString sMsgTemp; // temp string msg.
    UINT nType = MB_OK; // style of msg. box
    UINT nIDhelp = 0; // help context ID for the msg.

    // Create a dialog object. of class CSumBlockDialog : public CDialog
    CSumBlockDialog oDlg;

    // Set the dialog class var using the block class var
    oDlg.m_nInAddInputs = m_nInAddInputs;
    oDlg.m_nInSubtractInputs = m_nInSubtractInputs;

    // While less than two input ports get user input
    while(n_inputs < 2)
    {
        // Return val of DoModal() fn of ancestor class CDialog is
        // checked to determine which btn was clicked.
        if(oDlg.DoModal() == IDOK)
        {
            // Assign CSumBlockDialog variable values to CSumBlock
            // variable values.
            m_nInAddInputs = oDlg.m_nInAddInputs;
            m_nInSubtractInputs = oDlg.m_nInSubtractInputs;

            // Print msg with variable value.
            //sMsg.Format( "\n CSumBlock::BlockDlgWndParameterInput() ,
            m_nInAddInputs = %d, m_nInSubtractInputs = %d\n",
            m_nInAddInputs, m_nInSubtractInputs);
            //AfxMessageBox(sMsg, nType, nIDhelp);
        }
        // Check input for correctness and warn user if aprop.
        n_inputs = m_nInAddInputs + m_nInSubtractInputs;

        if(n_inputs < 2)
        {
            sMsgTemp.Format( "\n CSumBlock::BlockDlgWndParameter
            Input() \n" );
            sMsg += sMsgTemp;
            sMsgTemp.Format( " No. of input ports = %d\n", n_inputs);
            sMsg += sMsgTemp;
            sMsgTemp.Format( " Two or more input ports are required!\n" );
            sMsg += sMsgTemp;
            AfxMessageBox(sMsg, nType, nIDhelp);
            sMsg.Format( "" ); // reset the msg since within a while loop
        }
    }
}
```

## 9.3.13 传递函数块对话框

以下六个步骤说明了如何为传递函数块实现基于对话框窗口的功能，涉及两个关键类：CTransferFnBlock 和 CTransferFnBlockDialog。

### 9.3.13.1 插入新对话框窗口并添加控件

插入一个新的对话框资源：将对话框的 ID 设置为 IDD_TRANSFERFN_BLK_DLG，标题设置为 TransferFnBlockDialog。保留对话框上的 OK 和 Cancel 按钮。按表 9.38 提供的内容添加控件，并如图 9.16 所示将它们放置在对话框窗口上。

开发者会注意到，分子和分母系数应以 s 的递减幂次指定，其中 s = σ + jω 是拉普拉斯变换表达式中使用的复变量。对于时变函数 f(t)，L[f(t)] = F(s) = B(s)/A(s)，其中 B(s) 和 A(s) 是 s 的多项式 [3]。有兴趣的读者应参考 Ogata [3] 的著作，第 2 章，拉普拉斯变换，以了解使用 MATLAB® [4] 求解 B(s)/A(s) 的部分分式展开、零点、极点和增益的示例。

### 9.3.13.2 将类附加到对话框窗口

在工作区窗格的 ResourceView 选项卡中选择 IDD_TRANSFERFN_BLK_DLG 资源，以在编辑器区域显示相应的对话框窗口，然后右键单击对话框以调用 ClassWizard。将出现“添加类”消息框：创建一个名为 CTransferFnBlockDialog、基类为 CDialog 的新类。

| 对象 | 属性 | 设置 |
| :--- | :--- | :--- |
| 静态文本 | ID | ID_TRANSFERFN_BLK_DLG_TXT_NUMER |
| | 标题 | 分子系数（s 的递减幂次）： |
| 编辑框 | ID | ID_TRANSFERFN_BLK_DLG_EB_NUMER |
| 静态文本 | ID | ID_TRANSFERFN_BLK_DLG_TXT_DENOM |
| | 标题 | 分母系数（s 的递减幂次）： |
| 编辑框 | ID | ID_TRANSFERFN_BLK_DLG_EB_DENOM |
| 按钮 | ID | ID_TRANSFERFN_BLK_DLG_BTN_OK |
| | 默认按钮 | 未选中 |
| | 标题 | &确定 |
| 按钮 | ID | IDCANCEL |
| | 标题 | &取消 |

![](img/6111abe16905abce988c6281cdf49178_286_0.png)

图 9.16 TransferFnBlockDialog 窗口，显示表 9.38 中指定的控件。

| 控件 | 变量名 | 类别 | 类型 |
| :--- | :--- | :--- | :--- |
| ID_TRANSFERFN_BLK_DLG_EB_NUMER | m_strNumerCoeffs | 值 | CString |
| ID_TRANSFERFN_BLK_DLG_EB_DENOM | m_strDenomCoeffs | 值 | CString |

### 9.3.13.3 将变量附加到对话框窗口控件

打开 ClassWizard，选择“成员变量”选项卡，将类名选择为 CTransferFnBlockDialog，选择要添加变量的控件 ID，单击“添加变量”，并按表 9.39 所示指定详细信息。

向 CTransferFnBlock 类添加两个新的 CString 变量："m_strNumerCoeffs" 和 "m_strDenomCoeffs"，分别用于保存分子和分母系数。现有的 "numer_coeffs_vec" 和 "denom_coeffs_vec" 指向双精度变量的指针可以保留，因为它们以后可能会用到。CTransferFnBlock 和 CTransferFnBlockDialog 类中的变量共享相同的名称，以方便使用。

### 9.3.13.4 为对话框窗口按钮添加功能

IDD_TRANSFERFN_BLK_DLG 对话框窗口的两个按钮是 OK 和 Cancel。按表 9.40 所示为 OK 按钮添加事件处理函数。保留 Cancel 按钮的当前事件处理函数，因为它已经调用 CDialog::OnCancel() 函数，因此不需要新代码。按如下内容编辑 OnTransferFnBlkDlgBtnOk() 函数。

```cpp
void CTransferFnBlockDialog::OnTransferFnBlkDlgBtnOk()
{
    // TODO: Add your control notification handler code here
    // DiagramEng (start)
    //AfxMessageBox("\n CTransferFnBlockDialog::OnTransferFnBlkDlgBtn
    Ok()\n", MB_OK, 0);
    // Update variable values with the Dlg Wnd control values
    UpdateData(TRUE);
    // Close the dialog wnd with OnOK()
    OnOK();
    // DiagramEng (end)
}
```

| 对象 | ID | 类 | COMMAND 事件处理程序 |
| :--- | :--- | :--- | :--- |
| OK 按钮 | ID_TRANSFERFN_BLK_DLG_BTN_OK | CTransferFnBlockDialog | OnTransferFnBlkDlgBtnOk() |
| Cancel 按钮 | IDCANCEL (默认) | CDialog | OnCancel() |

### 9.3.13.5 为初始化变量添加功能

CTransferFnBlock 和 CTransferFnBlockDialog 类的公共成员变量是“m_strNumerCoeffs”和“m_strDenomCoeffs”。按以下代码在 CTransferFnBlock 构造函数中初始化这些变量。

```cpp
CTransferFnBlock::CTransferFnBlock(CSystemModel *pParentSystemModel,
    CPoint blk_posn, EBlockShape e_blk_shape):
    CBlock(pParentSystemModel, blk_posn, e_blk_shape)
{
    ...
    // Init. the CString member vars.
    m_strNumerCoeffs = "0 2 1";
    m_strDenomCoeffs = "0 3 2 1";
    ...
}
```

### 9.3.13.6 添加重写的 BlockDlgWndParameterInput() 函数

向 CTransferFnBlock 类添加一个公共成员函数，原型为 void CTransferFnBlock::BlockDlgWndParameterInput(void)，并按以下代码编辑该函数。CTransferFnBlock 函数需要 CTransferFnBlockDialog 类的头文件，因此，在“Blk.cpp”源文件顶部添加 #include "TransferFnBlockDialog.h"。

```cpp
void CTransferFnBlock::BlockDlgWndParameterInput()
{
    CString sMsg;
    UINT nType = MB_OK;    // style of msg. box
    UINT nIDHelp = 0;    // help context ID for the msg.

    // Create a dialog object. of class CTransferFnBlockDialog : public CDialog
    CTransferFnBlockDialog oDlg;

    // Set the dialog class vars using the block class vars
    oDlg.m_strNumerCoeffs = m_strNumerCoeffs;
    oDlg.m_strDenomCoeffs = m_strDenomCoeffs;

    // Return val of DoModal() fn of ancestor class CDialog is checked to
    // determine which btn was clicked.
    if(oDlg.DoModal() == IDOK)
    {
        // Assign CTransferFnBlockDialog variable values to
        // CTransferFnBlock variable values.
        m_strNumerCoeffs = oDlg.m_strNumerCoeffs;
        m_strDenomCoeffs = oDlg.m_strDenomCoeffs;

        // Print msg with variable value.
        sMsg.Format("\n CTransferFnBlock::BlockDlgWndParameterInput(), m_strNumerCoeffs = %s, m_strDenomCoeffs = %s\n", m_strNumerCoeffs, m_strDenomCoeffs);
        AfxMessageBox(sMsg, nType, nIDHelp);
    }
}
```

