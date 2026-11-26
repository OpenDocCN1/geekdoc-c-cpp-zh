

其中 $\phi$ 是视场角，$w$ 是物体垂直于视线方向的宽度，$d$ 是到物体的距离。例如，25 英寸显示器宽约 22 英寸。距离 12 英寸时，水平视场角为 85 度；距离 20 英寸时为 58 度；距离 30 英寸时为 40 度。此公式同样可用于从相机镜头尺寸转换为视场角，例如，35 mm 相机（其画幅宽度为 36 mm）的标准 50 mm 镜头可得 $\phi = 2\arctan(36/(2\cdot 50)) = 39.6$ 度。

与物理设置相比，使用更窄的视场角会减弱透视效果，因为观看者会被放大到场景中。设置更宽的视场角会使物体看起来扭曲（如使用广角相机镜头），尤其是在屏幕边缘附近，并会夸大近处物体的比例。然而，更宽的视场角会让观看者感觉物体更大、更令人印象深刻，并且有优势是能让用户获得更多关于周围环境的信息。

将视锥体转换为单位立方体的透视变换矩阵由 [公式 4.71] 给出：

$$P_p = \begin{pmatrix}
\frac{2n}{r-l} & 0 & -\frac{r+l}{r-l} & 0 \\
0 & \frac{2n}{t-b} & -\frac{t+b}{t-b} & 0 \\
0 & 0 & -\frac{f+n}{f-n} & -\frac{2fn}{f-n} \\
0 & 0 & -1 & 0
\end{pmatrix}. \tag{4.71}$$

将此变换应用于一点后，将得到另一点 $\mathbf{q} = (q_x, q_y, q_z, q_w)^T$。该点的 $w$ 分量 $q_w$ 通常（大多数情况下）非零且不等于 1。要得到投影点 $\mathbf{p}$，需要除以 $q_w$，即，

$$\mathbf{p} = (q_x/q_w, q_y/q_w, q_z/q_w, 1). \tag{4.72}$$

矩阵 $P_p$ 始终确保 $z=f$ 映射到 $+1$，且 $z=n$ 映射到 $-1$。

远平面以外的物体将被裁剪，因此不会出现在场景中。透视投影可以处理无穷远的远平面，这使得公式 4.71 变为

$$P_p = \begin{pmatrix}
\frac{2n}{r-l} & 0 & -\frac{r+l}{r-l} & 0 \\
0 & \frac{2n}{t-b} & -\frac{t+b}{t-b} & 0 \\
0 & 0 & 1 & -2n \\
0 & 0 & 1 & 0
\end{pmatrix}. \tag{4.73}$$

总之，透视变换（任何形式）$P_p$ 被应用，随后进行裁剪和齐次化（除以 $w$），从而得到归一化设备坐标。

要获得 OpenGL 中使用的透视变换，首先乘以 $\mathbf{S}(1, 1, -1, 1)$，原因与正射变换相同。这仅仅取反了公式 4.71 中第三列的值。应用此镜像变换后，近平面和远平面值作为正值输入，且 $0 < n' < f'$，这与传统向用户展示的方式一致。然而，它们仍然表示沿世界负 $z$ 轴（即视图方向）的距离。供参考，OpenGL 公式如下：

$$
\mathbf{P}_{\text{OpenGL}} = \begin{pmatrix} \frac{2n'}{r-l} & 0 & \frac{r+l}{r-l} & 0 \\ 0 & \frac{2n'}{t-b} & \frac{t+b}{t-b} & 0 \\ 0 & 0 & \frac{f'+n'}{f'-n'} & -\frac{2f'n'}{f'-n'} \\ 0 & 0 & -1 & 0 \end{pmatrix}
$$

更简单的设置是仅提供垂直视场角 $\phi$、宽高比 $a = w/h$（其中 $w \times h$ 为屏幕分辨率）、$n'$ 和 $f'$。这将得到

$$
\mathbf{P}_{\text{OpenGL}} = \begin{pmatrix} c/a & 0 & 0 & 0 \\ 0 & c & 0 & 0 \\ 0 & 0 & \frac{f'+n'}{f'-n'} & -\frac{2f'n'}{f'-n'} \\ 0 & 0 & -1 & 0 \end{pmatrix}
$$

其中 $c = 1.0 / \tan(\phi/2)$。此矩阵与旧的 `gluPerspective()` 所做的完全相同，后者是 OpenGL 实用程序库（GLU）的一部分。某些 API（例如 DirectX）将近平面映射到 $z=0$（而非 $z=-1$），将远平面映射到 $z=1$。此外，DirectX 使用左手坐标系来定义其投影矩阵。这意味着 DirectX 沿正 $z$ 轴方向观察，并将近平面和远平面值作为正数呈现。DirectX 公式如下：

$$
\mathbf{P}_{[0,1]} = \begin{pmatrix} \frac{2n'}{r-l} & 0 & \frac{r+l}{r-l} & 0 \\ 0 & \frac{2n'}{t-b} & \frac{t+b}{t-b} & 0 \\ 0 & 0 & \frac{f'}{f'-n'} & -\frac{f'n'}{f'-n'} \\ 0 & 0 & 1 & 0 \end{pmatrix}
$$

DirectX 在其文档中使用行主序形式，因此此矩阵通常以转置形式呈现。使用透视变换的一个效果是，计算出的深度值与输入 $p_z$ 值不呈线性变化。使用公式 4.74-4.76 中的任意一个对

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_120_0.png)

**图 4.21.** 改变近平面距原点的距离的效果。距离 $f' - n'$ 保持恒定为 100。随着近平面越来越靠近原点，靠近远平面的点使用较小范围的归一化设备坐标（NDC）深度空间。这会导致 z 缓冲区在更远距离处的精度降低。

multiply with a point **p**, we can see that

$$\mathbf{v}=\mathbf{P}\mathbf{p}=\begin{pmatrix}\cdots\\\vdots\\dfrac{d p_z+e}{\pm p_z}\end{pmatrix}, \tag{4.77}$$

其中 $v_x$ 和 $v_y$ 的细节已省略，常数 $d$ 和 $f$ 取决于所选矩阵。例如，如果使用公式 4.74，则 $d=-(f'+n')/(f'-n')$，$c=-2f'n'/(f'-n')$，且 $v_z=-p_z$。要获得归一化设备坐标（NDC）中的深度，需要除以 $w$ 分量，从而得到

$$z_{\mathrm{NDC}}=\frac{d p_z+e}{p_z}=d-\frac{e}{p_z}. \tag{4.78}$$

对于 OpenGL 投影，$z_{\mathrm{NDC}}\in[-1,+1]$。可以看出，输出深度 $z_{\mathrm{NDC}}$ 与输入深度 $p_z$ 成反比。

例如，如果 $n'=10$ 且 $f'=110$（使用 OpenGL 术语），当 $p_z$ 沿负 $z$ 轴方向为 60 个单位（即中点）时，归一化设备坐标深度值为 0.833，而非 0。图 4.21 显示了改变近平面距原点距离的效果。近平面和远平面的位置会影响 z 缓冲区的精度。此效果在第 23.7 节中进一步讨论。

有几种方法可以提高深度精度。一种常见方法，我们称之为 *反转 z*，是将 $1.0-z_{\mathrm{NDC}}$ [978] 存储为浮点深度或整数。图 4.22 显示了比较。Reed [1472] 通过模拟表明

## 4.7. 投影

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_121_0.png)

图 4.22. 使用 DirectX 变换设置深度缓冲区的不同方式，即 z_NDC ∈ [0, +1]。左上角：标准整数深度缓冲区，此处显示为 4 位精度（因此 y 轴上有 16 个刻度）。右上角：远平面设置为 ∞，两轴上的微小偏移表明这样做不会损失太多精度。左下角：浮点底数具有 3 个指数位和 3 个尾数位。请注意 y 轴上的分布是非线性的，这使得 x 轴上的情况更糟。右下角：反转浮点深度，即 1 − z_NDC，因此分布要好得多。（插图由 Nathan Reed 提供。）

that using a floating point buffer with reversed z provides the best accuracy, and this is also the preferred method for integer depth buffers (which usually have 24 bits per depth). For the standard mapping (i.e., non-reversed z), separating the projection matrix in the transform decreases the error rate, as suggested by Upchurch and Desbrun [1803]. For example, it can be better to use P(Mp) than Tp, where T = PM. Also, in the range of [0.5, 1.0], fp32 and int24 are quite similar in accuracy, since fp32 has a 23-bit mantissa. The reason for having zNDC proportional to 1/fz is that it makes hardware simpler and compression of depth more successful, which is discussed more in Section 23.7.

Lloyd [1063] 提议使用深度值的对数来提高阴影贴图的精度。Lauritzen et al. [991] 使用前一帧的 z 缓冲区来确定最大近平面和最小远平面。对于屏幕空间深度，Kemen [881] 提议对每个顶点使用以下重映射：

```
z = w (log2(max(10^-6, 1 + w))fc - 1), [OpenGL]
z = w log2(max(10^-6, 1 + w))fc/2, [DirectX] (4.79)
```

其中 w 是投影矩阵之后顶点的 u 值，z 是顶点着色器输出的 z。常数 fc 为 fc = 2/log2(f + 1)，其中 f 是远平面。当此变换仅在顶点着色器中应用时，GPU 仍会在三角形上对顶点之间非线性变换后的深度进行线性插值（公式 4.79）。由于对数是单调

