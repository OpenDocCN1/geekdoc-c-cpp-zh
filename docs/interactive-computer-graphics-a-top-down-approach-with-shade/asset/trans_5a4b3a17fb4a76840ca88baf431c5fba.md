

## 9.6 一个简单的粒子系统

我们通过构建一个可扩展到更复杂行为的简单粒子系统来结束本讨论。我们的粒子都是牛顿的，因此它们的状态由位置和速度描述。此外，每个粒子可以有自己的颜色索引和质量。我们从以下结构开始：

```
typedef point4 vec4;
```

```
typedef struct particle
{
    int color;
    point4 position;
    vec4 velocity;
    float mass;
} particle;
```

这里我们为位置和速度使用四维齐次坐标。粒子系统是一个粒子数组

```
particle particles[MAX_NUM_PARTICLES];
```

我们可以按照以下方式初始化系统，使粒子位于边长为 2.0 的中心立方体内的随机位置，并具有随机速度：

```
int num_particles;
for(int i=0; i<num_particles; i++)
{
    particles[i].mass = 1.0;
    particles[i].color = i%NUM_COLORS;
    for(int j=0; j<3; j++)
    {
        particles[i].position[j] = 2.0*((float) rand()/RAND_MAX)-1.0;
        particles[i].velocity[j] = speed * 2.0*((float) rand()/RAND_MAX)-1.0;
    }
    particles[i].position[3] = 1.0;
    particles[i].velocity[3] = 0.0;
}
```

### 9.6.1 显示粒子

鉴于粒子的位置，我们可以使用任何喜欢的原始图元集来显示它。一个简单的起点是将每个粒子显示为一个点。以下是一个显示回调函数，它遍历我们拥有 num_particles 的粒子数组，

```
void display(void)
{
    glClear(GL_COLOR_BUFFER_BIT);
    for(i=0; i<num_particles; i++)
    {
        point_colors[i+24] = colors[particles[i].color];
        points[i+24] = particles[i].position;
    }
    glBindBuffer(GL_ARRAY_BUFFER, buffers[0]);
    glBufferData(GL_ARRAY_BUFFER, sizeof(points) + sizeof(colors), NULL,
                 GL_DYNAMIC_DRAW);
    glBufferSubData(GL_ARRAY_BUFFER, 0, sizeof(points), points);
    glBufferSubData(GL_ARRAY_BUFFER, sizeof(points), sizeof(colors), colors);
    glDrawArrays(GL_POINTS, 24, num_particles);
    glutSwapBuffers();
}
```

其中颜色存储在名为 colors 的数组中

```
typedef color4 vec4;
color4 colors[8] = {color4(0.0,0.0,0.0, 1.0), color4(1.0,0.0,0.0, 1.0),
                    color4(1.0,1.0,0.0, 1.0), color4(0.0,1.0,0.0, 1.0),
                    color4(0.0,0.0,1.0, 1.0), color4(1.0,0.0,1.0, 1.0),
                    color4(0.0,1.0,1.0, 1.0), color4(1.0,1.0,1.0, 1.0)};
```

### 9.6.2 更新粒子位置

我们使用空闲回调函数，利用经过时间和欧拉积分来更新粒子位置：

```
float last_time, present_time;
void idle(void)
{
    int i, j;
    float dt;
    present_time = glutGet(GLUT_ELAPSED_TIME); /* in milliseconds */
    dt = 0.001*(present_time - last_time); /* in seconds */
    for(i=0; i<num_particles; i++)
    {
        for(j=0; j<3; j++)
        {
            particles[i].position[j]+=dt*particles[i].velocity[j];
            particles[i].velocity[j]+=dt*forces(i,j)/particles[i].mass;
        }
        collision(i);
    }
    last_time = present_time;
    glutPostRedisplay();
}
```

位置使用速度进行更新，速度通过计算该粒子上的力来更新。我们假设时间间隔足够短，以便在更新状态时可以计算每个粒子上的力。更稳健的策略是先计算所有粒子上的所有力，并将结果放入可用于更新状态的数组中。

我们将使用碰撞函数使粒子保持在盒子内。它也可用于处理粒子之间的碰撞。

### 9.6.3 碰撞

我们使用碰撞函数使粒子保持在初始的轴对齐盒子内。我们的策略是增加每个粒子的位置，然后检查粒子是否越过了盒子的某一边。如果越过了某一边，我们可以将反弹视为反射。因此，我们只需改变法向速度的符号。如果恢复系数小于 1.0，粒子撞到盒子边时会减速。

```
float coef; /* coefficient of restitution */
void collision(int n)
{
    int i;
    for (i=0; i<3; i++)
    {
        if(particles[n].position[i] > 1.0)
        {
            particles[n].velocity[i] = -coef*particles[n].velocity[i];
            particles[n].position[i] = 1.0-coef*
            (particles[n].position[i]-1.0);
        }
        if(particles[n].position[i] < -1.0)
        {
            particles[n].velocity[i] = -coef*particles[n].velocity[i];
            particles[n].position[i] = -1.0-coef*
            (particles[n].position[i]+1.0);
        }
    }
}
```

### 9.6.4 力

如果力设置为零，粒子将沿直线路径在盒子中不断反弹。如果系数小于 1.0，最终粒子会减速停止。最容易添加的力是重力。例如，如果所有粒子具有相同的质量，我们可以通过以下方式在 y 方向添加重力项：

```
bool gravity = TRUE;
float forces(int i, int j)
{
    if(!(gravity)) return(0.0);
    else if(j==1) return(-1.0);
    else return(0.0);
}
```

我们可以通过在每次迭代开始时计算所有粒子对之间的距离，然后使用任何反平方项来添加排斥力或引力（参见练习 9.14）。本章末尾的练习建议对系统进行一些扩展。

### 9.6.5 群体行为

粒子系统最有趣的应用之一是模拟粒子之间的复杂行为。也许更准确的说法是，我们可以使用一些关于粒子如何相互作用的简单规则来产生看似复杂的行为。一个经典例子是模拟鸟类的群体行为。一大群鸟在不知道所有其他鸟位置的情况下如何维持群体？我们可以通过对粒子系统进行一些小修改来探讨一些可能性。

一种可能性是改变每个粒子的方向，使粒子转向系统中心。因此，每次更新系统时，我们计算平均位置：

```
float cm[3];
for (k=0; k<3; k++)
{
    cm[k]=0;
    for(i=0;i<num_particles;i++) cm[k]+=particles[i].position[k];
    cm[k]/=num_particles;
}
```

我们现在可以计算一个新的速度方向，它介于更新后的速度向量 particles[i].velocity 和从 particles[i].position 指向平均位置的向量之间，如图 9.10 所示。参见练习 9.20。

![](img/35e619ad054ed9864569136343c33f02_515_0.png)

## 9.7 基于语言的模型

图（例如我们在第 8 章中介绍的树和 DAG）只是表示对象之间层次关系的一种方式。在本节中，我们将探讨用于表示关系的基于语言的模型。这些方法不仅提供了一种替代的关系展示方式，还导致了描述对象（如植物和地形）的过程式方法。

如果我们观察自然对象，例如植物，我们会发现虽然没有两棵树是完全相同的，但我们可能毫不费力地区分两种树木。已经提出了各种方法，每次运行程序时都会给出不同的实现，但它们都有定义结构的清晰规则。我们将探讨使用树数据结构来生成看起来像植物的对象。

在计算机科学中，树数据结构用于描述计算机语言和自然语言中句子成分的分析。对于计算机程序，进行此分析是编译计算机程序中语句的一部分。对于自然语言，我们分析句子以确定它们在语法上是否正确。从正确句子的分析中得到的树给出了该句子的结构或语法。对树中单个元素（即单词）的解释赋予了句子的意义或语义。

如果我们只看语言的语法，语言规则与表示句子的树的形式之间存在直接关联。我们可以将此想法扩展到图形中的层次对象，将一组规则与树结构模型相关联。这些系统称为 **树语法**。语法可以由一组符号和一组符号替换规则（或称为 **产生式**）定义，这些规则指定如何用一个或多个符号替换一个符号。典型的规则写作如下

```
A -> BC,
B -> ABA.
```

给定一组产生式，我们可以生成无限多个字符串。通常，在任何给定时间，可以应用于给定符号的规则不止一个，如果我们随机选择应用哪个规则，每次执行程序时都可以生成不同的字符串。可以编写程序，不仅生成这样的字符串

