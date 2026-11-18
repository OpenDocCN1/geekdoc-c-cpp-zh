

![](img/35e619ad054ed9864569136343c33f02_432_0.png)

## 图 7.33 正方形位移的凸起映射。

```
point4 points[6];
point2 tex_coord[6];

void mesh()
{
    point4 vertices[4] = {
        point4(0.0, 0.0, 0.0, 1.0),
        point4(1.0, 0.0, 0.0, 1.0),
        point4(1.0, 0.0, 1.0, 1.0),
        point4(0.0, 0.0, 1.0, 1.0)
    };

    points[0] = vertices[0];
    tex_coord[0] = point2(0.0, 0.0);
    points[1] = vertices[1];
    tex_coord[1] = point2(1.0, 0.0);
    points[2] = vertices[2];
    tex_coord[2] = point2(1.0, 1.0);
    points[3] = vertices[2];
    tex_coord[3] = point2(1.0, 1.0);
    points[4] = vertices[3];
    tex_coord[4] = point2(0.0, 1.0);
    points[5] = vertices[0];
    tex_coord[5] = point2(0.0, 0.0);
}
```

我们将这些数据作为顶点属性发送到 GPU。

位移图在应用程序中作为数组生成。位移数据在数组 data 中。法线图通过对两个分量求差来近似偏导数，并将第三个分量设为 1.0 来形成数组 normals。由于这些值作为颜色存储在纹理图像中，分量被缩放到区间 (0.0, 1.0)。

```
const int N = 256;

float data[N+1][N+1];
vec3 normals[N][N];

for(int i = 0; i < N+1; i++)
    for(int j = 0; j < N+1; j++)
        data[i][j]=0.0;

for(int i = N/4; i < 3*N/4; i++)
    for(int j = N/4; j < 3*N/4; j++)
        data[i][j] = 1.0;

for(int i = 0; i < N; i++)
    for(int j = 0; j < N; j++)
    {
        vec4 n = vec3(data[i][j] - data[i+1][j], 0.0, data[i][j] -
            data[i][j+1]);
        normals[i][j] = 0.5*normalize(n) + 0.5;
    }
```

数组 normals 然后通过构建纹理对象发送到 GPU。我们将投影矩阵、模型视图矩阵、光照位置和漫反射光照参数作为 uniform 变量发送到着色器。由于表面是平坦的，法线是恒定的，可以作为 uniform 变量发送到着色器。同样，切线向量是恒定的，可以是与多边形在同一平面内的任何向量，也可以作为 uniform 变量发送到顶点着色器。

我们现在转到顶点着色器。在这个简单示例中，我们希望在纹理空间中进行计算。因此，我们必须将光照向量和视线向量都转换到该空间。所需的变换矩阵由法线、切线和副法线向量组成。

法线和切线在对象坐标中指定，必须首先转换为视觉坐标。所需的变换矩阵是法线矩阵，即模型视图矩阵左上角 3 x 3 子矩阵的逆转置（参见练习 7.30）。我们假设该矩阵在应用程序中计算并作为另一个 uniform 变量发送到着色器。然后我们可以使用转换后的法线和切线来在视觉坐标中给出副法线。最后，我们使用这三个向量将视线向量和光照向量转换到纹理空间。以下是顶点着色器：

```
/* bump map vertex shader */

out vec3 L; /* light vector in texture-space coordinates */
out vec3 V; /* view vector in texture-space coordinates */
out vec2 st; /* texture coordinates */

in vec2 texcoord;
in vec4 vPosition;

uniform vec3 Normal;
uniform vec4 LightPosition;
uniform mat4 ModelView;
uniform mat4 Projection;
uniform mat4 NormalMatrix;
uniform vec3 objTangent;

void main()
{
    gl_Position = Projection*ModelView*vPosition;

    st = texcoord;

    vec3 eyePosition = vec3(ModelView*vPosition);
    vec3 eyeLightPos = LightPosition.xyz;

    /* normal, tangent, and binormal in eye coordinates */
    vec3 N = normalize(NormalMatrix*Normal);
    vec3 T = normalize(NormalMatrix*objTangent);
    vec3 B = cross(N, T);

    /* light vector in texture space */
    L.x = dot(T, eyeLightPos-eyePosition);
    L.y = dot(B, eyeLightPos-eyePosition);
    L.z = dot(N, eyeLightPos-eyePosition);
    L = normalize(L);

    /* view vector in texture space */
    V.x = dot(T, -eyePosition);
    V.y = dot(B, -eyePosition);
    V.z = dot(N, -eyePosition);

    V = normalize(V);
}
```

我们对片段着色器的策略是，将应用程序作为法线图的纹理图提供归一化的扰动法线。片段着色器由以下代码给出：

```
in vec3 L;
in vec3 V;
in vec2 st;

uniform vec4 DiffuseProduct;
uniform sampler2D texMap;

void main()
{
    vec4 N = texture2D(texMap, st);
    vec3 WN = normalize(2.0*N.xyz-1.0);
    vec3 LL = normalize(L);
    float Kd = max(dot(N.xyz, LL), 0.0);
    gl_FragColor = Kd*DiffuseProduct;
}
```

纹理图中的值被缩放回区间 (-1.0, 1.0)。漫反射乘积是在应用程序中计算的向量，其每个分量都是漫反射光照分量和漫反射材质分量的乘积。

请注意，此示例不使用顶点着色器中计算的纹理空间视线向量。如果我们想添加镜面项，则需要这些向量。我们只是触及了凸起映射的表面（可以说）。它最强大的许多应用是在与过程纹理生成结合时，我们将在第 8 章中进一步探讨。

## 7.11 合成技术

迄今为止，我们一直假设我们想要形成单个图像，并且形成该图像的对象具有不透明表面。OpenGL 通过 alpha (α) 混合提供了一种机制，可以创建具有半透明对象的图像等效果。Alpha 通道是 RGBA（或 RGBα）颜色模式中的第四个颜色。与其他颜色一样，应用程序可以控制每个像素的 A（或 α）值。但是，在 RGBA 模式下，如果启用混合，α 值控制 RGB 值如何写入帧缓冲区。由于来自多个对象的片段可以为同一像素的颜色做出贡献，我们说这些对象被混合或合成在一起。我们可以使用类似的机制来混合图像。

### 7.11.1 不透明度和混合

表面的不透明度是衡量有多少光线穿过该表面的指标。不透明度为 1（α = 1）对应于完全不透明的表面，阻挡所有入射光线。不透明度为 0 的表面是透明的；所有光线都穿过它。不透明度为 α 的表面的透明度或半透明度由 1 − α 给出。

考虑图 7.34 中显示的三个均匀照明的多边形。假设中间多边形是不透明的，前面多边形（离观众最近）是透明的。如果前面多边形完全透明，观众将只看到中间多边形。但是，如果前面多边形只是部分不透明（部分透明），类似于彩色玻璃，观众看到的颜色是前面和中间多边形颜色的混合。由于中间多边形是不透明的，观众

![](img/35e619ad054ed9864569136343c33f02_436_0.png)

## 图 7.34 半透明和不透明多边形。

看不到后面多边形。如果前面多边形是红色，中间是蓝色，她会看到品红色，这是由于颜色的混合。如果我们让中间多边形只是部分不透明，她会看到所有三个多边形颜色的混合。

在计算机图形学中，我们通常一次将一个多边形渲染到帧缓冲区。因此，如果我们想使用混合或合成，我们需要一种方法将不透明度作为片段处理的一部分来应用。我们可以使用源像素和目标像素的概念，就像我们在第 7.3 节中使用源位和目标位一样。在处理多边形时，会计算像素大小的片段，如果可见，则根据使用的着色模型为其分配颜色。到目前为止，我们一直使用片段的颜色（由着色模型和任何映射技术计算得出）来确定帧缓冲区中片段屏幕坐标位置处像素的颜色。如果我们将片段视为源像素，将帧缓冲区像素视为目标，我们可以以各种方式组合这些值。使用 α 值是按片段控制混合的一种方法。组合多边形颜色类似于将两块彩色玻璃连接成一块具有更高不透明度和不同于原始任何一块颜色的单块玻璃。

如果我们用四元素（RGBα）数组表示源像素和目标像素

```
s = [s_r, s_g, s_b, s_a],
d = [d_r, d_g, d_b, d_a],
```

那么合成操作将 d 替换为

```
d' = [b_s*s_r + c*d, b_g*s_g + c*d, b_b*s_b + c*d, b_a*s_a + c*d_a].
```

常数数组 b = [b_r, b_g, b_b, b_a] 和 c = [c_r, c_g, c_b, c_a] 分别是源混合因子和目标混合因子。与 RGB 颜色一样，超过 1.0 的 α 值被限制（或钳制）为最大值 1.0，负值被钳制为 0.0。我们可以选择 α 的值以及组合源值和目标值的方法，以实现各种效果。

