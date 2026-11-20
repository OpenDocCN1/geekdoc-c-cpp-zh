

你首先加载两张背景图片，并将它们的标识符保存在 offImg 和 onImg 变量中（第 2–3 行）。bkgndImg 变量保存当前背景图片，当用户单击开关时，该图片会发生变化。程序启动时，开关处于断开状态，因此程序将 bkgndImg = offImg（第 4 行）。第 6–7 行调整图形窗口的宽度和高度，使其与背景图片的大小匹配，第 8 行在图形窗口中绘制背景图片（此处为 offImg）。第 10–17 行创建四个文本框（用于三个电阻和电池电压），并调整其大小，使它们正好位于背景图片中对应位置的上方。在第 18–21 行，你为这些文本框设置默认值。在第 23 行，你为 MouseDown 事件注册一个处理程序，因为你需要知道用户何时单击开关。第 24 行为 TextTyped 事件注册一个处理程序，因为当用户在四个文本框中的任何一个中输入新值时，你会自动计算并显示 I、V1、V2 和 V3 的值。

### 第 3 步：切换开关

当用户单击开关时，你需要更改背景图片以切换开关。添加清单 12-4 中的 OnMouseDown 子程序：

```
Sub OnMouseDown ' Switches the background image
    x = GraphicsWindow.MouseX
    y = GraphicsWindow.MouseY
    If ((x > 185) And (x < 245) And (y > 300) And (y < 340)) Then
        If (bkgndImg = offImg) Then
            bkgndImg = onImg
        Else
            bkgndImg = offImg
        EndIf
        UpdateUserInterface()
    EndIf
End Sub
```

清单 12-4：更改背景图片

该子程序首先获取鼠标单击点的 x 坐标和 y 坐标，并将它们分别设置到变量 x 和 y 中（第 2–3 行）。第 4 行随后检查该点是否位于开关的矩形区域内；如果鼠标位于开关边界内，子程序在第 5–8 行切换 bkgndImg 变量的当前值（从开变为关，或从关变为开），然后调用 UpdateUserInterface() 子程序来切换背景图片并更新计算值（第 10 行）。稍后你将看到，如果用户断开开关，程序仅显示 offImg 背景图片；I、V1、V2 和 V3 的值不会显示，因为当开关断开时，电路中没有电流流过。

### 第 4 步：响应更改

添加清单 12-5 中的 OnTextTyped 子程序。当用户在四个文本框中的任何一个中输入新值时，将调用此子程序。如你所见，此子程序仅调用 UpdateUserInterface()，它会更新 UI 以显示 V、R1、R2 和 R3 的当前值以及开关的状态。

```
Listing 12-5: The OnTextTyped subroutine

1 Sub OnTextTyped
2   UpdateUserInterface()
3 EndSub
```

### 第 5 步：更新程序界面

现在添加清单 12-6 中的 UpdateUserInterface 子程序。

```
1 Sub UpdateUserInterface ' Puts new values on the background
2   GraphicsWindow.DrawImage(bkgndImg, 0, 0)
3   If (bkgndImg = onImg) Then
4     R1 = Controls.GetTextBoxText(R1Text)
5     R2 = Controls.GetTextBoxText(R2Text)
6     R3 = Controls.GetTextBoxText(R3Text)
7     V = Controls.GetTextBoxText(VText)
8     TotR = R1 + R2 + R3
9     If (TotR > 0) Then
10      I = V / TotR
11      V1 = Math.Round((I * R1 * 100) / 100)
12      V2 = Math.Round((I * R2 * 100) / 100)
13      V3 = Math.Round((I * R3 * 100) / 100)
14      I = Math.Round(I * 100) / 100
15      GraphicsWindow.DrawText(130, 80, V1 + " V")
16      GraphicsWindow.DrawText(270, 80, V2 + " V")
17      GraphicsWindow.DrawText(415, 230, V3 + " V")
18      GraphicsWindow.DrawText(34, 100, I + " A")
19     EndIf
20   EndIf
21 EndSub
```

清单 12-6：UpdateUserInterface 子程序

UpdateUserInterface 子程序首先重新绘制所选的背景图片。如果开关处于断开位置，第 3 行的 If 语句为“假”，子程序结束；UI 不会显示任何计算值（因为电路中没有电流流过）。但如果当前背景图片是 onImg（这意味着开关已闭合），子程序将继续计算 I、V1、V2 和 V3 的值。它首先收集四个文本框的内容（第 4–7 行）。然后，它通过将 R1、R2 和 R3 的值相加来计算总电阻（第 8 行）。如果总电阻大于 0（第 9 行），子程序将计算流经电路的电流（I）（第 10 行）以及 V1、V2 和 V3 的值，并将每个值四舍五入到最近的百分位（第 11–14 行）。随后，子程序在背景图片上方的正确位置显示计算出的值（第 15–18 行）。

此程序的大部分工作是设计 GUI（绘制背景图片并将文本框定位在背景图片上方）。随后，你需要编写处理事件、执行计算和显示结果的代码。恭喜；你刚刚制作了一个虚拟电路！

在下一节中，你将编写一个 GUI 程序，用于解释 Small Basic 库中的另一个对象，即 Flickr 对象。

> **试一试 12-3**
>
> 考虑将此模拟改为其他内容的方法。使用不同的背景图片，例如建筑蓝图、披萨或你所在社区的 Google Maps 照片。然后更新文本框的位置以及输入内容的逻辑/数学，以匹配你的新主题。访问 http://tiny.cc/sharesimulation/ 展示你的程序并查看其他人创建的内容。

## 编写你自己的图片查看器

在本节中，你将创建一个名为 ImageViewer.sb 的图片查看器，它根据用户的搜索输入显示来自 Flickr（一个照片共享网站）的图片。Small Basic 为你提供了一个名为 Flickr 的对象，用于从 Flickr 网站获取图片：http://www.flickr.com/。图 12-7 显示了该程序的 GUI。

> **注意**
>
> 使用 Flickr 对象需要 Small Basic 1.1 或更高版本。

![](img/4f18c322037ed1f8f46837dd6e5e99d0_189_0.png)

图 12-7. ImageViewer.sb 程序的示例输出

ImageViewer.sb 程序包含一个文本框，用户在其中输入搜索标记，以及一个按钮（标记为 Next）。当用户单击按钮时，程序使用 Flickr 对象获取（并显示）与用户搜索标记匹配的图片。该程序如清单 12-7 所示。

```
' ImageViewer.sb
GraphicsWindow.DrawText(10, 14, "Search for an image.")
tagText = Controls.AddTextBox(140, 10)
Controls.SetSize(tagText, 100, 26)
Controls.AddButton("Next", 305, 10)

Controls.ButtonClicked = OnButtonClicked

Sub OnButtonClicked
   tag = Controls.GetTextBoxText(tagText)
   If (tag <> "") Then
      img = ImageList.LoadImage(Flickr.GetRandomPicture(tag))
      If (img = "") Then
         GraphicsWindow.ShowMessage("No images found.", "Sorry.")
      Else
         GraphicsWindow.Width = ImageList.GetWidthOfImage(img)
         GraphicsWindow.Height = ImageList.GetHeightOfImage(img) + 40
         GraphicsWindow.DrawImage(img, 0, 40)
      EndIf
   EndIf
EndSub
```

清单 12-7：从 flickr 加载图片

程序首先设计 GUI（第 2–5 行）并注册 ButtonClicked 事件处理程序（第 7 行）。当按钮被单击时，OnButtonClicked 子程序从文本框获取搜索文本并将其保存在 tag 变量中（第 10 行）。如果 tag 不为空（第 11 行），代码将使用给定的标记文本在 Flickr 中搜索随机图片，然后使用 Flickr.GetRandomPicture() 获取 URL（第 12 行）。

该 URL 将传递给 ImageList.LoadImage()，它从文件或 Internet 加载图片并将其保存到 img 变量中（第 12 行）。如果 img 为空，这意味着 Flickr 未找到带有用户标记的图片，你会在消息框中通知用户（第 14 行）。如果 Flickr 找到了图片，你会将图形窗口的大小调整为加载图片的尺寸（第 16–17 行），并在文本框和按钮正下方绘制图片（第 18 行）。

**试一试 12-4**

编写一个程序来询问用户他们最喜欢的动物是什么。然后使用 Flickr 对象搜索该动物并显示返回的图片。接下来，询问用户“喜欢这个吗？”并向他们显示两个标记为 Yes 和 No 的按钮。如果用户单击 Yes，在消息框中显示 Hooray！如果他们单击 No，显示该标记的另一张随机图片并问“这个怎么样？”继续这些步骤，直到用户单击 Yes。你刚刚将一个简单的程序变成了一个游戏！

