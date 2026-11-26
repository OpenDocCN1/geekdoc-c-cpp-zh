

## 9.2.2. Code9A: 集中式目标检测

逆操作也适用。假设 $u$ 的笛卡尔坐标由 $(u_x, u_y)$ 给出，则

$\phi = \tan^{-1} \frac{u_y - c_y}{u_x - c_x},$

$r_u = \sqrt{(u_x - c_x)^2 + (u_y - c_y)^2}.$

Code9A 展示了用于在区域内检测目标的天线仿真。假设天线放置在区域中央，并具备执行全向及定向信号传输的功能。集中式系统允许进行传输，以便检测目标并生成诸如目标距中心的距离、相对于 x 轴逆时针方向的开口角 $\varphi$ 以及笛卡尔 (x, y) 坐标等信息。

图 9.4 显示了 Code9A 的输出。输出包含四个用于输入的编辑框、四个用于激活进程的按钮、一个用于显示天线及其目标的绘图区域，以及一个用于显示天线扫描结果的列表视图窗口。Code9A 说明了使用全向和定向天线在其范围内检测目标。

![](img/a8606142bc4a7ea7790e3e66c279b754_289_0.png)

图 9.4 集中式检测系统的 Code9A 输出。

图 9.4 绘图区域中的初始输出中间有一个红色方块（在 Windows 上显示），用于表示天线中心。假设反弹信号的发送和接收均基于此点。首先在编辑框中输入需要检测的传感器数量。按下 GenerateTarget 按钮后，输入变为活动状态，该按钮会在绘图区域生成显示为小深色方框的传感器。

仿真从时间 t = 0 开始，按下 Omnidirectional 或 Directional 按钮时，该值每次增加 1。Omnidirectional 按钮在索引半径处激活天线进行全圆扫描。Directional 按钮扫描扇区，该扇区从 x 轴的角度 α 开始，在指定半径处的角度覆盖为 θ。在图 9.4 中，绘图区域显示了时间 t = 2 时半径为 3 个单位的定向天线在扇区中的输出，该扇区从 α = 270° 开始并扫描 θ = 80°。扇区内覆盖了三个目标，即 u1α、u1θ 和 u2θ。这些目标与先前的扫描一起列在列表视图窗口中，即 t = 0 时（半径为 4 个单位的全向扫描）和 t = 1 时（α = 0°、θ = 80°、半径为 4 个单位的定向扫描）。

Code9A 的源文件为 Code9A.h 和 Code9A.cpp。应用程序中使用了一个名为 CCode9A 的单一类。表 9.1 列出了本项目中使用的变量和对象。本应用程序中的目标表示为数组 u_i，它是结构 TARGET 中的一个对象。目标 u_i 在绘图区域中显示，其笛卡尔主坐标声明为 CHome，相应的 Windows 坐标声明为 WHome。笛卡尔坐标通过结构 PT 声明。COrigin 是天线在笛卡尔坐标中的位置，而 WOrigin 是相应的 Windows 坐标。目标总数为 m，其中 z 个被检测到。目标按顺序编号以便相互区分。时间 t 时检测到的目标编号表示为 Q[t][i]。

输入包括用于起始角和扇区角的编辑框 eAlpha 和 eTheta。对于天线覆盖范围，eW 是目标数量的输入，而 eRadius 是定向天线的覆盖范围。输出是由 home 和 end 界定的绘图区域。输出还通过表格在列表视图窗口中生成。

| 变量 | 类型 | 描述 |
|---|---|---|
| alpha, beta, theta | double | 扫描中的起始角、结束角和扇区角，分别为 |
| bCompute, bTarget, bGraph | CButton | 用于 Compute、Generate Targets 和 New Graph 的按钮，分别为 |
| bOmni, bDir | CButton | 用于全向和定向传输的按钮，分别为 |
| CHome, CEnd | PT | 绘图区域的 Windows 左上角和右下角点，分别为 |
| COrigin, WOrigin | PT, CPoint | 天线的笛卡尔坐标和 Windows 坐标，分别为 |
| eW, eRadius | CEdit | 用于目标数量和传输范围的编辑框，分别为 |
| eAlpha, eTheta | CEdit | 用于起始角和扇区角的编辑框，分别为 |
| home, end | CPoint | 绘图区域的笛卡尔左上角和右下角点，分别为 |
| m, z | int | 目标总数和检测到的目标数量，分别为 |
| Q[t][i] | int | 时隙 t 中的目标编号 i |
| radius | double | 天线的传输半径 |
| t | int | 仿真时隙 |
| table | CListCtrl | 用于显示 Q[t][i] 的列表视图窗口 |
| u[i] | TARGET | 目标 i |

图 9.5 说明了 Code9A 的组织结构，展示了所有函数。构造函数 CCode9A() 创建主窗口、一个用于目标数量的输入编辑框以及两个按钮 bNGraph 和 bCompute。该函数调用 Initialize() 为绘图区域中目标的位置生成随机坐标。目标使用 DrawNodes() 绘制。它们使用 OnPaint() 在绘图区域中更新和显示。

按钮 bNGraph 调用 OnNewGraph() 以使用目标的新坐标刷新图形。该函数调用 Initialize() 获取新的随机坐标，并通过 Invalidate() 更新显示。另一个按钮 bCompute 调用 OnCompute() 从输入框读取目标数量。OnCompute() 创建用于半径、起始角和扇区角的编辑框作为输入。

OnCompute() 还创建用于全向的 bOmni 和用于定向的 bDir 按钮。这两个按钮很重要，因为它们激活两种传输模式。bOmni 调用 OmniDirectional() 根据全向传输执行目标搜索，而 bDir 通过调用 OnDirectional() 执行定向传输。

在扇区搜索中，OnDirectional() 在调用 Cover() 之前读取 alpha 和 theta 值，以根据目标坐标确定角度 \(\phi\) 和距中心的距离 \(r\)。这两个值分别根据方程 9.3 和 9.4 计算得出。相对于中心，扇区可能指向第一、第二、第三或第四象限。这些相对方向可以通过将目标坐标与其中心进行比较来确定。Cover() 内部的以下代码验证方向：

```
tau=atan((u[i].C_Home.y-c.y) / (u[i].C_Home.x-c.x));
if (u[i].C_Home.x<c.x && u[i].C_Home.y>=c.y)
    phi=fabs(tau);
if (u[i].C_Home.x>=c.x && u[i].C_Home.y>=c.y)
    phi=PI-fabs(tau);
if (u[i].C_Home.x<c.x && u[i].C_Home.y<=c.y)
    phi=PI+fabs(tau);
if (u[i].C_Home.x>=c.x && u[i].C_Home.y<=c.y)
    phi=2*PI-fabs(tau);
tmpsqrt = pow(u[i].C_Home.x-c.x,2.0) + pow(u[i].C_Home.y-c.y,2.0);
if ((phi>=alpha && phi<=beta) && (tmpsqrt<=radius))
{
    z++;
    Q[z][t]=i;
}
```

如果目标在搜索操作中属于圆或扇区，则将其检测到。检测到的目标列为 Q[t][i]，其中 i 是其识别号，t 是检测的时隙。该信息通过 ShowTable() 在列表视图窗口中显示。

以下给出了 Code9A.h 和 Code9A.cpp 的完整源代码：

```
//Code9A.h
#include <afxwin.h>
#include <fstream>
#include <afxcmn.h>
#define IDC_COMPUTE 500
#define IDC_NEWGRAPH 501
#define IDC_OMNI 502
#define IDC_DIR 503
#define M 50 // max #targets
using namespace std;
typedef struct //Cartesian points
{
    double x, y;
} PT;

typedef struct
{
    PT CHome;
    CPoint WHome;
} TARGET;
class CCode9A : public CFrameWnd
{
private:
    TARGET u[M+1];
    PT COrigin;
    CPoint WOrigin;
    double radius, alpha, theta;
    int Q[M+1][M+1];
    int idc, m, t, z;    //m=#targets, z=#targets detected, t=time
    CListCtrl table;
    CEdit eW, eRadius, eAlpha, eTheta;
    CStatic sRadius, sAlpha, sTheta, sTime;
    CButton bCompute, bTarget, bNGraph;
    CButton bOmni, bDir;
    CPoint home, end;   //Windows home, end
    PT CHome, CEnd; //CHome, CEnd-Cartesian home, end
public:
    CCode9A();
    ~CCode9A();
    void Initialize();
    CPoint ConvertCW(PT);
    PT ConvertWC(CPoint);
    void DrawNodes();
    void Cover(bool);
    void ShowTable();
    afx_msg void OnCompute();
    afx_msg void OnNewGraph();
    afx_msg void OnOmnidirectional();
    afx_msg void OnDirectional();
    afx_msg void OnPaint();
    DECLARE_MESSAGE_MAP();
};

class CMyWinApp : public CWinApp
{
public:
    virtual BOOL InitInstance();
};
CMyWinApp MyApplication;

BOOL CMyWinApp::InitInstance()
{
    m_pMainWnd = new CCode9A;
    m_pMainWnd->ShowWindow(m_nCmdShow);
    return TRUE;
}

//Code9A.cpp
#include "Code9A.h"
#define PI 3.142

