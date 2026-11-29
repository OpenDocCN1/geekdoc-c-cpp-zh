

```
texture Texture;

// Shader spec 2.0 allows for a max of 59 bones
#define MaxBones 59
float4x4 Bones[MaxBones];

sampler TexSampler = sampler_state
{
    Texture = (Texture);
};

float3 LightDirection1 = normalize(float3(1, 1, 2));
float3 LightDirection2 = normalize(float3(1, 1, -2));
float3 LightColor = float3(1, 1, 1);

struct VertexShaderInput
{
    float4 Position : POSITION0;
    float3 Normal : NORMAL0;
    float2 TextureCoord : TEXCOORD0;
    float4 BoneIndex : BLENDINDICES0;
    float4 BoneWeight : BLENDWEIGHT0;
};

struct VertexShaderOutput
{
    float4 Position : POSITION0;
    float2 TextureCoord : TEXCOORD0;
    float3 Light1 : COLOR0;
    float3 Light2 : COLOR1;
};

VertexShaderOutput VertexShaderFunction(VertexShaderInput input)
{
    VertexShaderOutput output;

    output.TextureCoord = input.TextureCoord;

    float4x4 boneTransform = 0;
    boneTransform += Bones[input.BoneIndex.x] * input.BoneWeight.x;
    boneTransform += Bones[input.BoneIndex.y] * input.BoneWeight.y;
    boneTransform += Bones[input.BoneIndex.z] * input.BoneWeight.z;
    boneTransform += Bones[input.BoneIndex.w] * input.BoneWeight.w;

    float4 bonePosition = mul(input.Position, boneTransform);
    float4 worldPosition = mul(bonePosition, World);
    float4 viewPosition = mul(worldPosition, View);
    output.Position = mul(viewPosition, Projection);

    float3 normal = normalize(mul(input.Normal, boneTransform));
    output.Light1 = max(dot(normal, LightDirection1), 0) * LightColor;
    output.Light2 = max(dot(normal, LightDirection2), 0) * LightColor;

    return output;
}

}
float4 PixelShaderFunction(VertexShaderOutput input) : COLOR0
{
    float4 color = tex2D(TexSampler, input.TextureCoord);
    color.rgb *= (input.Light1 + input.Light2);
    return color;
}

technique Technique1
{
    pass Pass1
    {
        VertexShader = compile vs_2_0 VertexShaderFunction();
        PixelShader = compile ps_2_0 PixelShaderFunction();
    }
}
```

在HLSL中，许多事情在遵循约定时会自动发生。第一个例子出现在文件顶部：变量World、View、Projection、Bones和Texture会变成参数，因为它们是全局定义的。LightDirection1、LightDirection2和LightColor也是参数，并且已为它们分配了默认值。

两个结构体定义了传递给顶点着色器和像素着色器的数据——VertexShaderInput和VertexShaderOutput。这些结构体可以命名为任何名称，结构体中的字段也可以命名为任何名称。然而，冒号后面的部分由HLSL规范控制（在此例中为2.0，即Xbox 360支持的最高版本）。冒号后面的名称将顶点数据映射到着色器中用作输入和输出数据的结构体。

第一个着色器是顶点着色器，将为网格中的每个顶点调用。顶点着色器的主要工作是确定顶点的最终位置。由于顶点着色器中所做的任何操作都不会改变纹理坐标，这些坐标会被原样复制。然后创建一个矩阵（矩阵实际上是一组由4行4列组成的16个数字，在HLSL中可以表示为float4x4）。这个矩阵是通过将X、Y、Z和W分量乘以它们的权重值来创建的，这些权重值范围从零到一。

在这个着色器中，我只检查控制顶点的第一个骨骼，但一个顶点可能由两个或更多骨骼控制。考虑一下你手肘处的皮肤；位置由你的上臂骨（肱骨）和两个前臂骨（桡骨和尺骨）决定。要在着色器中处理多个骨骼，为每个额外的骨骼添加一个BLENDINDICESX和一个BLENDWEIGHTX（将X替换为骨骼的索引），然后创建一个组合变换。

接下来的几行使用HLSL的mul函数将矩阵相乘，得到最终变换后的位置。秘密揭晓了：World、View和Projection矩阵只是为了方便而设计的抽象——在着色器级别，它们被合并为一个矩阵。

最后一项任务是改变法线向量（回顾一下，法线向量是垂直于顶点所在平面表面的向量），然后使用变换后的法线来计算光照如何影响输出颜色。光照强度由光照方向与法线的点积决定。如果光照与法线平行，该值将为1，光照将处于全强度；如果光照垂直，则无效果（点积将为零）；如果光照在“法线平面下方”，max HLSL函数会将负点积结果设为零，光照将无效果。

像素着色器从顶点着色器结束的地方继续，并为每个发送到屏幕的像素调用。纹理数据使用文件顶部设置的TexSampler和纹理坐标，通过tex2D HLSL方法读取。纹理坐标是介于零和一之间的一对数字，每个顶点通常称为U和V，V映射到2D图像文件的X和Y坐标，并指定纹理如何“包裹”3D模型。像素着色器对纹理像素颜色所做的唯一更改是应用光照颜色。

着色器的最后一部分定义了着色器函数的名称以及这些函数支持的HLSL版本。一个着色器可以有多个通道，因此一个通道的结果可以链接到下一个通道。一个着色器也可以有多个技术，这使得将通道分组并从XNA/C#端调用它们变得简单。

## 使用模型动画

我知道上一节可能会让你感到头晕，但如果你通读几遍，你就离在游戏中使用3D建模工具中创建的动画时间轴只差一点点调整了！这是需要处理的大量信息，所以如果需要读几遍才能“明白”，请不要难过——我花了一个月才达到那个阶段，这也是我撰写这本Wrox Blox的动机。

时间轴动画是一组关键帧和骨骼变换。在每个关键帧中，一组索引变换描述了该帧的骨骼骨骼变换。这些变换的应用方式与前一个示例中应用的变换完全相同。对上一个示例的第一个调整是从模型数据中获取关键帧列表。添加到内容管道处理器中的以下代码提取关键帧并将其添加到MeshAnimationInfo：

```
foreach (var timeline in skel.Animations) {
    foreach (var bone in timeline.Value.Channels) {
        Int32 boneIdx = ani.BoneNames[bone.Key];
        foreach (var frame in bone.Value) {
            if (!ani.Timelines.ContainsKey(timeline.Key))
                ani.Timelines[timeline.Key] = new List<AnimationFrame>();
            if (ani.Timelines[timeline.Key].Count - 1
                < bone.Value.IndexOf(frame))
                ani.Timelines[timeline.Key].Add(
                    new AnimationFrame() { Time = frame.Time });
            ani.Timelines[timeline.Key][bone.Value.IndexOf(frame)].
                BoneTransforms[boneIdx] = frame.Transform;
        }
    }
}
```

要理解这个示例，首先了解动画数据的存储方式很有帮助。在模型数据中，骨骼的Animation属性包含一个时间轴列表。一个时间轴具有一个Channels列表，即动画中受影响的骨骼。每个骨骼都保存着该骨骼参与的帧列表。

我发现这种层次结构令人困惑且容易出错，因此我将数据复制到一个新的时间轴、帧和骨骼变换层次结构中。我也发现使用帧号的整数索引比使用帧的Time属性（它是TimeSpan）更容易。使用帧号，我可以跳转到特定帧，但使用TimeSpan作为索引，我需要遍历每个键，查看键是否大于我正在搜索的值，如果是，则使用前一个键作为索引值。

帧号索引还解决了我在加载模型时遇到的几个帧问题。第一个是Autodesk的Softimage Mod Tool Pro，它忽略每秒帧数设置，始终以60帧每秒导出，这可能不是动画预期的值。第二个问题是Mod Tool Pro在FBX文件中只支持一个时间轴。要拥有多个动画，我为每个动画使用一个帧范围。“Walk”可能是帧0到50，“Jump”是帧100到150，“Duck”是帧200到220。使用帧号索引使这两个问题都易于解决。

要在机器人模型中使用动画，将以下代码添加到Update方法中：

```
protected override void Update(GameTime gameTime) {
    KeyboardState keys = Keyboard.GetState();

    float eTime = (float)gameTime.ElapsedGameTime.TotalSeconds;
    frame += eTime * 30; // 30 FPS animation rate
    frame = Math.Floor(frame) > robotAnim.Timelines["Take 001"].Count ? 0 : frame;

    if (keys.IsKeyDown(Keys.Escape))
        this.Exit();
    else if (keys.IsKeyDown(Keys.S))
        armAngle += e * eTime;
    else if (keys.IsKeyDown(Keys.W))
        armAngle -= e * eTime;

    armAngle = MathHelper.Clamp(armAngle, -1 * MathHelper.PiOver2, 0f);

    robotAnim.BoneTransforms.CopyTo(robotTransforms);
    foreach (var trans in
        robotAnim.Timelines["Take 001"][(int)frame].BoneTransforms)
        robotTransforms[trans.Key] = trans.Value;

    robotTransforms[robotAnim.BoneNames["RightArm"]] =
    Matrix.CreateRotationY(armAngle)
    * robotTransforms[robotAnim.BoneNames["RightArm"]];

    robotTransforms[robotAnim.BoneNames["LeftArm"]] =
    Matrix.CreateRotationY(armAngle)
    * robotTransforms[robotAnim.BoneNames["LeftArm"]];

    robotTransforms[robotAnim.BoneNames["LeftShoulder"]] =
    Matrix.CreateRotationY(armAngle)
    * robotTransforms[robotAnim.BoneNames["LeftShoulder"]];

    for (int i = 1; i < robotTransforms.Length; i++)
    {
        robotTransforms[i] = robotTransforms[i]
        * robotTransforms[robotAnim.BoneParent[i]];
    }

    for (int i = 0; i < robotTransforms.Length; i++)
}
```

