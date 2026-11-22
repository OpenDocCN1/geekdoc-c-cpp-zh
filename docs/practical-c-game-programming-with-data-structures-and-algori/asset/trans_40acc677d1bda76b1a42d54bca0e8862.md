

```cpp
billboard->size = { billboard->source.width / billboard->source.height,
1.0f };
billboard->origin = Vector2Scale(billboard->size, 0.5f);
billboard->blendingMode = BLEND_ADDITIVE;
billboard->renderQueue = Component<RenderQueueType>::AlphaBlend;
imposters.push_back(imposter);
}
```

在上面的示例中，我们首先创建了一个名为 imposter 的空 SceneActor，然后创建并向 SceneActor 添加了一个 BillboardComponent。现在它已成为场景的一部分。Scene 类会自动处理所有 SceneActor 的更新和渲染。

一个重要的设置是上面代码示例中的混合模式。现在正是回顾我们在第 4 章中学习过的各种混合模式的好时机。为了获得更明亮、更闪亮的效果，我们使用加法混合模式。对于其他效果，例如雨滴或漂浮的灰尘，我们可以使用乘法混合。

尽管许多 3D 游戏中大量使用了广告牌，但它们并非没有缺点：

- **缺乏深度**：由于它们是平面的，广告牌无法从所有角度准确传达深度，近距离观察或从侧面看时可能会很明显。
- **细节有限**：广告牌最适合远处的物体或效果；近距离观察时，3D 的错觉可能会破裂。
- **过度绘制**：使用许多重叠的广告牌（例如在密集的粒子效果中）可能会导致过度绘制，这可能会影响性能。

然而，广告牌渲染仍然是一种有效的技术，并广泛用于 3D 游戏场景中。广告牌一个特别流行的用例是渲染粒子效果。我们将在下一节中探讨其实现。

## 使用粒子系统渲染视觉效果

在许多游戏场景中，我们渲染和管理大量的广告牌来创建爆炸（由多个火焰四边形组成）、雨滴或水花等效果——通常涉及数百或数千张小图像。这些效果通常依赖于粒子系统，这是一个管理器类，用于随时间生成、动画化和回收单个粒子。

实现视觉惊艳效果的基本概念在于如何以数学和程序化的方式对关键属性进行动画处理。这些粒子的常见关键属性包括但不限于以下内容：

| 属性 | 描述 |
|---|---|
| position | 每个粒子的位置可能会因物理（风、重力等）、数学公式（爆炸、魔法攻击）或手动创建的路径而改变——通常会结合所有这些方法。 |
| velocity | 一个 3D 向量 (x, y, z)，定义粒子的路径。例如，(1,0,0) 沿 X 轴移动，而 (0,1,0) 向上移动。 |
| initialColor | 这是粒子在创建时的色调。其他属性（例如 dimSpeed 浮点属性）通常控制这种颜色随时间的褪色方式。 |
| initialSpeed | 这设置了粒子沿其速度的移动速率，受风或水阻力等因素的影响。 |
| lifetime | 生命周期是粒子保持活动状态的持续时间。一旦过期，粒子就会消失，新的粒子可能会生成以维持效果。 |

表 7.2 - 用于对粒子进行动画处理的常见示例属性

现代游戏引擎提供了一大套可用于微调最复杂效果的属性。它们甚至允许粒子与场景中的其他物理对象交互——例如允许粒子在地面上弹跳，或受到游戏世界重力的影响，等等。

## 实现粒子动画效果

Demo7Particle 演示了将数千个广告牌用作喷泉状粒子效果的用法（参见图 7.3）。同样，我们将粒子系统实现为一个组件，以便以后可以重复使用。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_241_0.png)

图 7.3 - 使用广告牌渲染粒子

让我们从单个粒子的定义开始（在 ParticleComponent.h 中）：

```cpp
struct Particle { // Struct to represent a particle
    Vector3 position; // position in 3D world
    Vector3 velocity; // the moving velocity
    float life; // Remaining life of the particle
    float maxlife; // Total life duration of the particle
    Color color; // Particle color
};
```

在这个代码片段中，每个粒子都定义为一个 C++ 结构体 Particle，其中包含对其进行动画处理所需的属性。

这里是作为每个粒子效果管理类的新组件：

```cpp
class ParticleComponent : public Component {
public:
    bool CreateFromFile(const char* path, int maxp, Vector3 v, Color ic = WHITE, Vector3 isp = {0,0,0});
    void Update(float deltaTime) override;
    void Draw(void) override;

protected:
    int maxParticles = 500;
    Vector3 offset = Vector3{ 0,0,0 };
    Color initialColor = Color{255,255,255,255};
    Vector3 initialSpeed = Vector3{0,0,0};
    Texture2D texture = { 0 };
    std::vector<Particle> particles;
    virtual void EmitParticles(float deltaTime);
};
```

每个粒子流都有一个 particles 数组（声明为 vector）来存储所有活动粒子。maxParticles 的默认值设置为 500，以控制每个粒子系统可以生成多少个粒子。

ParticleComponent.cpp 中的虚函数 EmitParticles() 是控制在需要时如何生成新粒子的控制器：

```cpp
void ParticleComponent::EmitParticles(float deltaTime) {
    int particlesToEmit = 5; // Emit rate
    Vector3 origin = Vector3Add(_SceneActor->Position, offset);
    for (int i = 0; i < particlesToEmit && particles.size() < maxParticles; i++) {
        Particle particle;
        particle.position = origin;
        // Random velocity with some upward direction
        particle.velocity.x = (float(rand()) / RAND_MAX - 0.5f) * 2.0f;
        particle.velocity.y = (float(rand()) / RAND_MAX) * 2.0f + 2.0f; // Upward velocity
        particle.velocity.z = (float(rand()) / RAND_MAX - 0.5f) * 2.0f;
        Vector3Add(particle.velocity, initialSpeed);
        particle.life = particle.maxLife = 2.0f + float(rand()) / RAND_MAX * 2.0f; // Life in seconds
        particle.color = initialColor; // Initial color
        particles.push_back(particle);
    }
}
```

在上面的代码片段中，每帧新粒子的创建被限制为最多 5 个新粒子，如果达到最大粒子数，则不会创建新粒子。

注意 在前面的代码中，您也可以将变量 particlesToEmit 设为粒子系统的可配置属性。

所有粒子的生成位置都基于原始变量。它是 SceneActor 的位置加上一个偏移变量。这为调用者代码指定的特定位置生成粒子提供了灵活性。

当您需要在相对于 SceneActor 位置的指定位置生成粒子，并且偏移变量可能随时间变化时，这非常有用。例如，如果您有一个玩家角色，一个由 SceneActor 的 3D 角色模型表示的法师，您可以在每一帧计算法师右手的偏移位置，并添加一个火球粒子效果，该效果将始终附着在法师角色的右手上。

接下来，我们在 Update() 函数中对粒子进行动画处理：

```cpp
void ParticleComponent::Update(float deltaTime)
{
    for (auto& particle : particles) {
        // Update particle position based on velocity
        particle.position.x += particle.velocity.x * deltaTime;
        particle.position.y += particle.velocity.y * deltaTime;
        particle.position.z += particle.velocity.z * deltaTime;

        // Apply gravity
        particle.velocity.y = - 9.8f * deltaTime;

        // Decrease particle life
        particle.life -= deltaTime;
        float lifeRatio = particle.life / particle.maxLife;

        // Fade out as life decreases
        particle.color.a = static_cast<unsigned char>(255 * lifeRatio);
    }
}
```

Update() 函数负责根据粒子的速度计算所有粒子的新位置，对垂直速度应用重力，并按 deltaTime 更新生命。粒子在生命周期结束时逐渐淡出，方法是计算粒子颜色的 alpha 分量。

对于达到生命周期时长限制的粒子，它们在这里被回收：

```cpp
// Remove dead particles
particles.erase(remove_if(
    particles.begin(), particles.end(),
    [](const Particle& p){return p.life<=0;}),
    particles.end());
```

当一些粒子被移除时，我们可能需要生成一些新粒子：

```cpp
// Emit new particles
EmitParticles(deltaTime);
}
```

在前面的代码片段中，一些粒子达到了生命周期的末端并被移除，但我们将继续发射新粒子，因此粒子总数不会减少到零。

## 多通道渲染效果

在第 6 章中，我们学习了如何使用材质来获得更真实的光照效果以及法线贴图等技术。现在，让我们深入探讨如何使用阴影来实现更高的真实感。然而，我们需要学习一种新的渲染技术，即多次渲染同一对象，但每次渲染通道使用不同的设置。阴影是需要使用多通道渲染的图形效果之一。

## 渲染阴影

阴影增加了深度、真实感和空间感，但计算成本高昂。一种常见的方法是阴影贴图，它使用深度纹理来检查表面上的每个点是否被光源照亮或被物体遮挡。这种方法需要理解光线、投射阴影的物体和接收阴影的表面之间的关系。

与一次性生成所有先前项目最终图像的单通道渲染不同，实时投射阴影通常需要每帧多次通道——一次从光源的角度构建阴影贴图，然后再从相机的视角进行一次。这种多通道渲染也是泛光或运动模糊等效果的基础。

