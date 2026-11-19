

动画。您将看到 CCircles 对象 Sun、Earth、Moon、Venus 和 Mercury（抱歉我们不会去火星或更远的地方）。还显示为文档类成员的圆形对象有 oSun、oEarth、oMoon、oVenus 和 oMercury。这第二组对象（名称以 "o" 开头）描述了一组行星的初始参考位置，在动画中反复使用。双精度变量 PhiEarth 也作为成员变量包含在内。这表示地球在其圆形轨道上的位置角，是动画的驱动参数。如您将看到的，PhiEarth 在动画过程中递增，其他行星位置角（以及月球）均以 PhiEarth 为基准定义。

当程序开始执行时，我们的“太阳系”在 OnNewDocument 函数中配置。表 8.11 显示了代码。OnNewDocument 的第 07 行声明了动画中用于太阳、月球和每个行星的直径变量，第 08 行设置了每千公里 2 像素的 DiameterScale。相应地，第 09–12 行设置了动画中使用的行星和月球直径。第 13 和 14 行设置太阳直径（DiamS），包括一个“调整因子”，以防止太阳在显示中过大。基于适当的直径值，第 15–19 行使用 CCircles 类的 AdjustCircle 函数定义一组圆形对象，这些对象将在动画中代表行星、月球和太阳。请注意，此时所有对象都简单地定位于全局坐标的原点。

在下一块代码中，第 20 行声明了每个旋转天体的轨道距离变量（半径），然后第 21 行将显示的 DistanceScale 设置为每百万公里 2 像素。请注意，DiameterScale（第 08 行）和 DistanceScale（第 21 行）使用的比例值不同。当然，相等的值会产生更准确的动画，但不幸的是，月球和行星将不超过一个像素（与天体大小相比，太阳系中的距离非常遥远）。相应地，第 22–24 行然后设置行星轨道距离。第 25 和 26 行用于使用另一个“调整因子”设置月球的轨道距离，以使月球在远离地球缩放直径的轨道上运行。此时，the

### 表 8.11 PlanetsDoc.cpp 中 OnNewDocument 的列表

```
01 /* This is the listing of the OnNewDocument function*/
02 BOOL CPlanetsDoc::OnNewDocument()
03 {
04   if (!CDocument::OnNewDocument()) return FALSE;
05   #if TODO: add reinitialization code here
06   // (SDI documents will reuse this document)
07   double DiamMercy, DiamV, DiamE, DiamMn, DiamS;
08   double DiameterScale = 2.; // 2 pixels/thousand km
09   DiamE = DiameterScale * 13.; //EarthDiameter = 13 thousand km
10  DiamV = DiameterScale * 12.; //VenusDiameter = 12
11  DiamMn = DiameterScale * 5.; //MercuryDiameter = 5
12  DiamMn = DiameterScale * 3.5; //MoonDiameter = 3.5
13  double SunFudge = 1.40;
14  DiamS = SunFudge * DiameterScale * 1390.; //SunDiameter = 1390;
15  oEarth.AdjustCircle (DiamE);
16  oVenus.AdjustCircle (DiamV);
17  oMercury.AdjustCircle (DiamMncy);
18  oMoon.AdjustCircle (DiamMn);
19  oSun.AdjustCircle (DiamS);
20  double RadMercy, RadV, RadE, RadMn;
21  double DistanceScale = 2.; // 2 pixels/million km
22  RadE = DistanceScale * 150.; //EarthDistance = 150 million km
23  RadV = DistanceScale * 108.; //VenusDistance = 108
24  RadMercy = DistanceScale * 58.; //MercuryDistance = 58
25  double MoonFudge = 40.;
26  RadMn = MoonFudge * DistanceScale * 0.39; // MoonDistance = 0.39
27  oEarth.Move(RadE, 0);
28  oVenus.Move(RadV, 0);
29  oMercury.Move(RadMercy, 0);
30  oMoon.Move(RadE+RadMn, 0);
31  PhiEarth = 0;
32  return TRUE;
33 }
```

轨道距离在第 27–30 行用于调用 CCircles Move 函数，以将行星和月球相对于太阳定位。最后，第 31 行将 PhiEarth 的值初始化为零。请注意，在离开 OnNewDocument 函数时，我们初始化的太阳系的太阳位于全局原点（基于其默认基点位置），行星和月球沿 x 轴排成一条直线。

OnNewDocument 执行后，OnDraw 函数开始并为 Planets 程序创建初始显示窗口。OnDraw 函数如表 8.12 所示。OnDraw 函数中第一行添加的代码出现在第 07 行，其中调用文档类函数 PositionBodies 来定位太阳系天体并为显示做准备。这是 OnDraw 函数中的关键代码行，PositionBodies 函数的操作将在下方详细说明。不过，首先请注意，表 8.12 中 OnDraw 函数的其余行完全用于将太阳、行星和月球绘制到窗口中。第 08 和 09 行选择黑色笔和红色画笔。第 10 行然后将红色太阳绘制为带有黑色轮廓的填充圆。第 11 行提供蓝色画笔，第 12 行绘制“蓝色行星”。最后，第 13–16 行以黑色绘制其余行星和月球。

### 表 8.12 PlanetsView.cpp 中 OnDraw 的列表

```
01 /* This is the listing of the OnDraw function*/
02 void CPlanetsView::OnDraw(CDC* pDC)
03 {
04    CPlanetsDoc* pDoc = GetDocument();
05    ASSERT_VALID(pDoc); if(!pDoc)return;
06    // TODO: add draw code for native data here
07    pDoc->PositionBodies(m_CenterX, m_CenterY);
08    pDC->SelectObject(&m_BlackPen);
09    pDC->SelectObject(&m_RedBrush);
10   pDoc->Sun.FillCircle(pDC);
11   pDC->SelectObject(&m_BlueBrush);
12   pDoc->Earth.FillCircle(pDC);
13   pDC->SelectObject(&m_BlackBrush);
14   pDoc->Venus.FillCircle(pDC);
15   pDoc->Mercury.FillCircle(pDC);
16   pDoc->Moon.FillCircle(pDC);
17 }
```

现在让我们考虑 CPlanetsDoc 类中 PositionBodies 函数的操作。当太阳系首次绘制到窗口中时会调用此函数，并且在动画的每个步骤中也会调用它。在每个动画步骤中，文档类成员变量 PhiEarth 由视图类 OnTimer 函数递增到一个新值，该函数还会调用 UpdateAllViews。这将执行 OnDraw 函数，使 PositionBodies 再次运行，作为动画的基石，使用递增后的 PhiEarth。表 8.13 显示了 PositionBodies 函数的代码。

PositionBodies 的参数列表显示，在调用函数时它接收整数变量 CenterX 和 CenterY。在 OnDraw 中，传递给 PositionBodies 的参数是视图类的成员变量（m_CenterX 和 m_CenterY）。它们由 OnSize 函数设置，以表示当前窗口的中心坐标。PositionBodies 函数最终使用 CenterX 和 CenterY 将动画太阳系（即太阳）的中心定位在窗口中心。但是，该函数以第 04–08 行的代码开始，检索行星、太阳和月球（oEarth、oVenus 等）的初始化表示。如前所述，地球的轨道位置角是关键动画参数，第 09–12 行使用轨道周期进行角度调整，以 PhiEarth 为基准计算其他天体的位置角。例如，以这种方式，金星（第 10 行）的角位置增加速度比地球的角位置快 62%。

计算每个天体的轨道位置角后，第 13–15 行然后围绕太阳全局旋转（即公转）每个行星，此时太阳仍位于窗口坐标的原点。第 16–18 行同样将月球定位在其绕地球的轨道上。最后，在所有行星和月球都相对于太阳正确定位于其轨道上后，第 19–23 行在每个对象的 DMove 函数中使用 CenterX 和 CenterY。这将整个组件移动，使太阳位于窗口中心，行星和月球正确地围绕其定位。在 PositionBodies 函数结束时，CCircles 对象 Sun、Earth、Venus、Mercury 和 Moon 都已更新为适合当前 PhiEarth 值的位置。然后 OnDraw 函数继续将太阳系绘制到窗口中。当程序开始时，

