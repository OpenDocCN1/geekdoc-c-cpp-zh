

## 理解方向光

方向光模拟一个无限远处的光源，例如太阳或月亮。因此，来自方向光的所有光线都是平行的，且光线强度在整个场景中保持一致，不受距离影响。

方向光的关键特性如下：

- 平行光线：由于光源被视为无限远处，所有光线彼此平行。
- 恒定强度：光线强度不随距离减弱，因此在整个场景中保持均匀。
- 由方向定义：方向光由方向向量指定，指示光线来自何处，而非特定位置。

方向光对表面的光照效果通常使用兰勃反射模型（漫反射着色）来计算。基本计算如下：

- 表面法向量（N）：特定点上表面的垂直法向量。
- 光线方向向量（L）：方向光来向的归一化方向，通常在整个场景中保持不变。
- 漫反射：光照的漫反射分量通过表面法向量与光线方向向量的点积计算得出：

```
Diffuse Intensity = max(0, dot(N,-L));
```

这将得到一个 0 到 1 之间的值，表示该点的亮度。

- 最终颜色：然后将此强度值乘以光线颜色和表面颜色，以得到该点的最终颜色。

在视频游戏图形渲染中，由于太阳和月亮距离遥远，其光线在室外场景中可以建模为方向光。

Demo6LightShader 演示了如何在着色器中实现方向光：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_216_0.png)

图 6.4 – 方向光着色器演示

计算方向光照所需的输入顶点属性包括顶点的世界空间位置、法向量和纹理坐标（适用于贴图对象）：

```
layout(location = 0) in vec3 vertexPosition;
layout(location = 2) in vec3 vertexNormal;
layout(location = 1) in vec2 vertexTexCoord;
```

接下来，计算方向光照所需的输入顶点属性是顶点的世界空间位置、其法向量和纹理坐标（如果对象使用贴图）：

```
uniform mat4 matModel;
uniform mat4 matView;
uniform mat4 matProjection;
```

然而，我们还需要知道方向光源的颜色和方向：

```
uniform vec3 lightDirection; // Directional Light direction (normalized)
uniform vec3 lightColor; // Color of the directional light
```

我们将传递给片元程序的数据是世界空间位置、法线和方向光。我们将在片元程序中计算最终光照强度：

```glsl
// Output to fragment shader
out vec3 FragPosition;
out vec3 FragNormal;
out vec3 directionalLight;

void main() {
  // Transform vertex position to world space
  fragPosition=vec3(matModel*vec4(vertexPosition, 1.0));
  // Transform the normal to world space and normalize
  fragNormal=mat3(transpose(inverse(matModel)))*vertexNormal;
  // Calculate the diffuse of directional lighting
  float diff = max(dot(fragNormal, -lightDirection), 0.0);
  directionalLight = lightColor * diff;
  // Transform vertex position for final position in screen space
  gl_Position=matProjection*matView*vec4(FragPosition,1.0);
}
```

前面的代码计算法线和方向光，并将值传递给片元程序。在片元程序中，我们计算受方向光影响的最终投影像素颜色：

```glsl
#version 330
in vec3 directionalLight; // Input from vertex shader
uniform vec4 colDiffuse; // The base color of the object
out vec4 fragColor; // Output color
void main() {
  // Apply lighting to the base color
  fragColor = vec4(colDiffuse.rgb * directionalLight, colDiffuse.a);
}
```

片元程序的最后一部分计算伽马校正。它调整颜色值，以考虑人眼感知光线的非线性方式。这是一种应用于颜色数据（尤其是 RGB）的幂律变换，以使值与人类的感知方式相匹配：

```glsl
//Calculate gamma correction
fragColor = pow(fragColor, vec4(1.0/2.2));
}
```

方向光照适用于室外 3D 场景。然而，它不适用于光线应随距离衰减的封闭空间。我们将为这类场景引入另一种光源：点光源。

## 理解点光源

点光源模拟一个小型、局部化的光源，例如灯泡、蜡烛或火把。点光源的光向各个方向辐射，其强度随距离递减，模拟现实生活中光线的行为。

点光源的关键特性如下：

- **全向性**：点光源从单一点向各个方向均匀发射光线。
- **衰减**：光线强度随距离递减，通常遵循平方反比定律。这种被称为衰减的效果，使近处物体看起来比远处物体更亮。
- **由位置定义**：与方向光不同，点光源由 3D 空间中的一个位置指定，并根据物体与光源的距离以不同方式影响物体。

点光源计算包括漫反射和衰减：

- **表面法向量（N）**：被照亮点上表面的垂直法向量。
- **光线方向向量（L）**：从表面点指向光源的向量，归一化为单位向量。
- **距离**：表面点与光源之间的距离。
- **衰减**：衰减通常使用平方反比定律建模：

```
float attenuation = 1.0 / (distance * distance);
```

或使用更可自定义的公式，例如：

```
float att = 1.0 / (constant + 0.5 * distance + 0.25 * (distance * distance));
```

- **漫反射**：漫反射分量与方向光一样使用兰勃反射模型计算，但包含额外的衰减因子：

```
Diffuse Intensity=max(0,dot(N,L))xAttenuation
```

- **最终颜色**：得到的强度乘以光线颜色和表面颜色。

让我们稍微修改 Demo6LightShader 以支持点光源。这次，我们加载一个不同的片元着色器程序来计算点光照：

```
shader = LoadShader(".../resources/shaders/glsl330/light_point.vs",
    ".../resources/shaders/glsl330/light_point.fs");
//...
SetShaderValue(shader, locLightPosition, &Position, SHADER_UNIFORM_VEC3);
// if light position move
```

光线围绕角色呈圆形分布，你可以看到光照效果的变化。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_219_0.png)

图 6.5 - 点光源演示

当光源移动时，你可以看到差异。光线强度根据物体到光源位置的距离而变化。

## 多光源渲染

到目前为止，我们的场景只使用了单一光源。然而，在真实游戏场景中，通常会有多个光源，包括方向光和点光源的组合。在这种情况下，所有光照计算都必须考虑多个光源。

raylib 的 rlights 模块提供对多个光源的支持。它包括专门用于光照计算的顶点着色器和片元着色器。要使用它，需要在主程序中包含 rlights.h 头文件。rlights.h 头文件定义了一个 Light 结构体，用于存储每个光源的位置、方向、类型和属性等信息。它同时支持方向光和点光源。它还提供了自己的顶点程序和片元程序。顶点程序位于 resources/shaders/glsl330/lighting.vs，而相应的片元程序位于 resources/shaders/glsl330/lighting.fs（https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main/resources/shaders/glsl330）。

示例项目 Demo6Light 从 raylib 的光照示例代码移植到 Knight。它展示了如何使用 rlights 模块。在图 6.6 所示的示例中，场景中使用了四个光源。按住鼠标右键，你可以旋转相机，并从不同角度观察光照如何影响机器人模型的表面。按下 Y、R、G 和 B 键可以分别开启或关闭每个单独的光源，让你看到每个光源对最终光照效果的贡献。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_220_0.png)

图 6.6 - 多光源渲染

