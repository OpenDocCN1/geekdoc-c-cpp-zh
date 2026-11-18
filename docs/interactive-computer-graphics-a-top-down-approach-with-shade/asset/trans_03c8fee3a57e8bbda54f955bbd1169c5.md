

![](img/35e619ad054ed9864569136343c33f02_254_0.png)

图 4.30 剪切变换的效果。

```
ST = [
  [ 2/(right-left), 0, 0, -(right+left)/(right-left) ],
  [ 0, 2/(top-bottom), 0, -(top+bottom)/(top-bottom) ],
  [ 0, 0, -2/(far-near), -(far+near)/(far-near) ],
  [ 0, 0, 0, 1 ]
]
```

必须在剪切之后、最终正射投影之前插入，因此最终矩阵是

```
N = M_orth ST.
```

left、right、bottom 和 top 的值是由剪切创建的直平行六面体视景体的顶点。这些值取决于原始视景体的边如何通过应用程序传递；它们可能需要从剪切作用于原始视景体角点的结果中确定。图 4.29 展示了进行此计算的一种方法。

斜投影的规范可以通过投影线与投影平面所成的角度 θ 和 ψ 来指定。参数 near 和 far 不受剪切影响。然而，视景体边与近平面交点的 x 和 y 值会被剪切改变，并变为 left、right、top 和 bottom。如果这些交点为 (x_min, near)、(x_max, near)、(y_min, near) 和 (y_max, near)，那么我们在第 3 章中对剪切的推导得出以下关系

```
left = x_min - near * cot theta,
right = x_max - near * cot theta,
top = y_max - near * cot phi,
bottom = y_min - near * cot phi.
```

### 4.4.6 交互式查看器

在本节中，我们将扩展旋转立方体程序，以包含模型-视图矩阵和正射投影矩阵，其参数可以交互式设置。与我们之前的立方体示例一样，我们可以选择在何处应用变换。在本示例中，我们将把模型-视图矩阵和投影矩阵发送到顶点着色器。因为模型-视图矩阵既可以用于变换对象，也可以用于定位相机，在本示例中我们将不使用鼠标函数，而是专注于相机位置和正射投影。稍后重新引入鼠标和空闲回调函数以重新启动立方体的旋转将是简单直接的。

彩色立方体在对象坐标中以原点为中心，因此无论我们将相机放置在哪里，目标点（at）都在原点。让我们使用极坐标定位相机，使得观察点（eye）的坐标为

```
eye = [ r cos theta ]
      [ r sin theta cos phi ]
      [ r sin theta sin phi ]
```

其中半径 r 是到原点的距离。我们可以让 up 方向为对象坐标中的 y 方向。这些值通过 LookAt 函数指定一个模型-视图矩阵。在本示例中，我们将使用以下显示回调函数，把模型-视图矩阵和投影矩阵都发送到顶点着色器：

```
void display() {
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
    eye[0] = radius*cos(theta);
    eye[1] = radius*sin(theta)*cos(phi);
    eye[2] = radius*sin(theta)*sin(phi);
    model_view = LookAt(eye, at, up);
    projection = Ortho(left, right, bottom, top, near, far);
    glUniformMatrix4fv(model_loc, 1, GL_TRUE, model_view);
    glUniformMatrix4fv(projection_loc, 1, GL_TRUE, projection);
    glDrawArrays(GL_TRIANGLES, 0, N);
    glutSwapBuffers();
}
```

对应的顶点着色器是

```
in vec4 vPosition;
in vec4 vColor;
out vec4 color;
uniform mat4 model_view;
uniform mat4 projection;
void main()
{
    gl_Position = projection*model_view*vPosition;
    color = vColor;
}
```

我们可以使用键盘回调函数来更改投影矩阵和相机位置。相机位置由 r、o 和 p 键控制，观察平行六面体的边由 x、y 和 z 键控制。

```
void mykey(unsigned char key, int mousex, int mousey)
{
    float dr = M_PI/180.0*5.0; // 5 degrees in radians
    if(key=='q'||key=='Q') exit(0);
    if(key == 'x') {left *= 1.1; right *= 1.1;}
    if(key == 'X') {left *= 0.9; right *= 0.9;}
    if(key == 'y') {bottom *= 1.1; top *= 1.1;}
    if(key == 'Y') {bottom *= 0.9; top *= 0.9;}
    if(key == 'z') {near *= 0.9; far *= 0.9;}
    if(key == 'Z') {near *= 1.1; far *= 1.1;}
    if(key == 'r') radius *= 2.0;
    if(key == 'R') radius *= 0.5;
    if(key == 'o') theta += dr;
    if(key == 'O') theta -= dr;
    if(key == 'p') phi += dr;
    if(key == 'P') phi -= dr;
    glutPostRedisplay();
}
```

请注意，当我们移动相机时，立方体图像的大小不会改变，这是使用正射投影的结果。然而，取决于半径，立方体的部分甚至全部可能被裁剪掉。这种行为是因为 Ortho 中的参数是相对于相机测量的。因此，如果我们通过增大半径将相机向后移动，但保持 near 和 far 距离不变，首先立方体的背面会被裁剪掉。最终，随着半径变得更大，整个立方体都会被裁剪掉。

现在考虑当我们更改 Ortho 中的参数时会发生什么。当我们增大 right 和 left 时，立方体在 x 方向上拉长。当我们增大 bottom 和 top 时，y 方向上也会出现类似现象。虽然这种立方体图像的畸变可能令人烦恼，但这是由于在 Ortho 中使用了非正方形的 x-y 矩形造成的。该矩形被映射到完整的视口，而视口保持不变。我们可以修改程序，以便同时增大或减小 left、right、bottom 和 top 的所有值，或者在对 Ortho 进行任何更改时修改视口（参见练习 4.28）。

## 4.5 透视投影

现在我们转向透视投影，这是使用具有有限焦距镜头的相机所获得的投影，或者在我们的合成相机模型中，投影中心是有限的。

与平行投影一样，我们将透视观察分为两部分：相机的定位和投影。定位的方式相同，我们可以使用 LookAt 函数。投影部分相当于为相机选择镜头。如第 1 章所见，镜头与胶片尺寸（或相机后部尺寸）的组合决定了相机前方世界中有多少部分出现在图像中。在计算机图形学中，当我们选择投影类型和观察参数时，我们会做出等效的选择。

对于物理相机，广角镜头能产生最具戏剧性的透视效果，靠近相机的物体看起来比远离镜头的物体大。长焦镜头产生的图像看起来平坦，接近平行视图。

首先，我们考虑简单投影的数学。我们可以将齐次坐标的使用扩展到投影过程，这使我们能够用一个 4 x 4 矩阵来表征特定的投影。

### 4.5.1 简单透视投影

假设我们在相机坐标系中，相机位于原点，指向负 z 方向。图 4.31 显示了两种可能性。在图 4.31(a) 中，相机后部与 z 方向正交且与镜头平行。这种配置对应于大多数物理情况，包括人类视觉系统和简单相机的情况。图 4.31(b) 所示的情况更一般；相机后部相对于前部可以有任何方向。我们详细考虑第一种情况，因为它更简单。然而，一般结果的推导遵循相同的步骤，应该是一个直接的练习（练习 4.6）。

如第 1 章所见，我们可以将投影平面放置在投影中心前方。如果我们对图 4.32(a) 的配置这样做，我们会得到图 4.33 所示的视图。空间中的一点 (x, y, z) 沿投影线投影到点 (xp, yp, zp)。所有投影线都经过原点，并且，因为投影平面垂直于 z 轴，

```
$z_p = d$.
```

因为相机指向负 z 方向，投影平面位于负半空间 z < 0 中，d 的值为负。

