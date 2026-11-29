
## 第 20 章

### 开源的基于模型的测试工具

大学教学的一个优势是，我有渴望尝试新技术的学生。我使用了 Robert V. Binder [Binder 2012] 创建的基于模型的测试（MBT）开源工具列表，并将选定的工具分配给六个学生团队。（大峡谷州立大学的研究生是典型的在职专业人士。）我帮助每个团队进行调查和尝试，但写作（除小修小改外）是他们的。

#### 20.1 ModelJUnit 2.5

ModelJUnit 工具由新西兰怀卡托大学的 Mark Utting 博士创建。模型编写为 Java 类，直接与 Java SUT 或适配器交互。ModelJUnit 2.5 使用 Java 5.0 的注解特性。然后它处理模型，生成对 SUT 的调用并评估 SUT 响应（不生成 JUnit 代码）[Binder 2012]。

##### 20.1.1 关于 ModelJUnit 2.5

ModelJUnit 工具是一个 Java 库，扩展自用于基于模型测试的 JUnit，并以开源许可证 GPL v2 发布。它曾是一个框架，但现在被视为一个库，可以作为独立工具使用。该工具的功能可以通过使用其自己的图形用户界面（GUI），或者将库包含到 Java 项目中来实现。ModelJUnit 能够分析用 Java 编写的有限状态机，并将其转换为相应的可视化表示。在从代码创建有限状态图后，可以根据用户偏好自动生成、定制和执行测试用例。

获取很简单——下载 ModelJUnit 不需要许可证。似乎没有随附的文档或用户手册来解释 ModelJUnit 软件的完整功能。尽管该项目呈现在三个网站上，每个网站托管该工具的不同版本，并且没有一个包含可用的文档版本。三个网址列在下面：

- http://sourceforge.net/projects/modeljunit/ 版本 2.5，项目当前网站
- http://www.cs.waikato.ac.nz/~marku/mbt/modeljunit/ 版本 2.0，beta 1。原始项目，由怀卡托大学托管
- http://modeljunit.sourceforge.net，项目当前信息网站

该工具软件似乎已被废弃，因为最后一次更新发生在 2014 年 1 月 13 日，而网站的“文档”最后更新于 2009 年 5 月 15 日。因此，上面提到的缺陷和建议更新不太可能被修复。

##### 20.1.2 在车库门控制器上使用 ModelJUnit 2.5

尽管车库门开启器的实现似乎不太复杂，但还是出现了几个问题。主要挑战并不是迫使 ModelJUnit 工具接受 GarageDoorOpener-FSM 定义。这最终是通过将完整的 ModelJUnit 源代码与我们的示例一起编译来实现的，而这似乎并不是进入该工具的预期做法。一旦工具加载了 FSM 并且测试已生成，所有状态都按预期出现，然而，在尝试不同配置时：事件 Laser_Crossed (e5) 和 Obstacle_Hit (e4) 很少被激活。此外，当标签部分中的“show unexplored states/actions”被激活时，出现比预期更多的状态和动作，并且出现“missing events Laser_Crossed and Obstacle_Hit”：由于缺乏文档和对该问题性质的理解，联系了当前项目维护者 Mark Utting，他确实提供了帮助。

以下是描述车库门控制器有限状态机的 Java 代码：

```java
import nz.ac.waikato.modeljunit.Action;
import nz.ac.waikato.modeljunit.FsmModel;
import nz.ac.waikato.modeljunit.RandomTester;
import nz.ac.waikato.modeljunit.Tester;
import nz.ac.waikato.modeljunit.coverager.CoverageMetric;
import nz.ac.waikato.modeljunit.coverage.TransitionCoverage;

public class GarageDoorOpener implements FsmModel
{
    private STATE state;
    public enum STATE
    {
        DOOR_UP,            //Door is currently up
        DOOR_DOWN,          //Door is currently down
        DOOR_STOPPED_DOWN,  //Door stopped while moving down
        DOOR_STOPPED_UP,    //Door stopped while moving up
        DOOR_CLOSING,       //Door currently closing
        DOOR_OPENING        //Door currently opening
    }

    private MOTOR_STATE motor_state;
    public enum MOTOR_STATE
    {
        MOTOR_UP,           //Motor going up
        MOTOR_DOWN,         //Motor going down
        MOTOR_STOPPED       //Motor stopped
    }

    public Object getState() {
        return state;
    }

    public GarageDoorOpener()
    {
        reset(true);
    }

    public void reset(boolean testing) {
        state = STATE.DOOR_DOWN;
        motor_state = MOTOR_STATE.MOTOR_STOPPED;
    }

    @Action public void Control_Signal()
    {
        if(state == STATE.DOOR_UP)
        {
            state = STATE.DOOR_CLOSING;
            motor_state = MOTOR_STATE.MOTOR_DOWN;
            return;
        }

        if(state == STATE.DOOR_DOWN)
        {
            state = STATE.DOOR_OPENING;
            motor_state = MOTOR_STATE.MOTOR_UP;
            return;
        }

        if(state == STATE.DOOR_STOPPED_DOWN)
        {
            state = STATE.DOOR_CLOSING;
            motor_state = MOTOR_STATE.MOTOR_DOWN;
            return;
        }

        if(state == STATE.DOOR_STOPPED_UP)
        {
            state = STATE.DOOR_OPENING;
            motor_state = MOTOR_STATE.MOTOR_UP;
            return;
        }

        if(state == STATE.DOOR_CLOSING)
        {
            state = STATE.DOOR_STOPPED_DOWN;
            motor_state = MOTOR_STATE.MOTOR_STOPPED;
            return;
        }

        if(state == STATE.DOOR_OPENING)
        {
            state = STATE.DOOR_STOPPED_UP;
            motor_state = MOTOR_STATE.MOTOR_STOPPED;
            return;
        }
    }

    public boolean End_Of_Down_TrackGuard() { return state == STATE.DOOR_CLOSING; }

    @Action public void End_Of_Down_Track()
    {
        state = STATE.DOOR_DOWN;
        motor_state = MOTOR_STATE.MOTOR_DOWN;
        return;
    }

    public boolean End_Of_Up_TrackGuard() { return state == STATE.DOOR_OPENING; }

    @Action public void End_Of_Up_Track()
    {
        state = STATE.DOOR_UP;
        motor_state = MOTOR_STATE.MOTOR_STOPPED;
        return;
    }

    public boolean Obstacle_HitGuard() { return state == STATE.DOOR_CLOSING; }

    @Action public void Obstacle_Hit()
    {
        state = STATE.DOOR_OPENING;
        motor_state = MOTOR_STATE.MOTOR_UP;
        return;
    }

    public boolean Laser_CrossedGuard() { return state == STATE.DOOR_CLOSING; }

    @Action public void Laser_Crossed()
    {
        state = STATE.DOOR_OPENING;
        motor_state = MOTOR_STATE.MOTOR_UP;
        return;
    }

    public static void main(String[] args)
    {
        Tester tester = new RandomTester(new GarageDoorOpener());
        tester.buildGraph();

        CoverageMetric trCoverage = new TransitionCoverage();
        tester.addListener(trCoverage);
        tester.addListener("verbose");
        tester.generate(20);

        tester.getModel().printMessage(trCoverage.getName() + " was" +
            trCoverage.toString());
    }
}
```

##### 20.1.3 总体评价

ModelJUnit 以库和 GUI 工具相结合的有吸引力的方式提供了大量功能。它提供了几个有用的入门示例，但没有解释如何将定制的有限状态机引入程序。唯一的文档由示例中的注释组成。这使得过程非常繁琐，并让用户质疑该工具的正确用法，而不是实际测试感兴趣的 FSM。此外，该应用程序有缺陷，并且会时不时冻结。

本节源自大峡谷州立大学研究生 Lisa Dohn、Roland Heusser 和 Abinaya Muralidharan 的报告。

#### 20.2 Spec Explorer

Spec Explorer 是在微软组织内部开发的。它是一个 Visual Studio 加载项，可从 C# 模型程序生成测试套件；它提供可视化和建模功能 [Binder 2012]。GVSU 学生报告称，自 2012 年以来它一直未在 .NET 环境中得到支持。

##### 20.2.1 关于 Spec Explorer

Spec Explorer 是 Visual Studio 的加载项工具，在 .NET 环境中提供基于模型的测试（MBT）功能。使用 Spec Explorer 进行 MBT 允许测试人员/开发人员使用 C# 或 Visual Basic 对其应用程序建模，并从这些模型生成状态机图和单元测试。Spec Explorer 可以从 MSDN 免费下载，安装是按客户端逐个进行的。它使用起来非常简单——不需要任何特殊配置；然而，学习该工具可能很困难，并且可能需要一些时间才能理解 Spec Explorer 的抽象级别。该工具在 MSDN 上有完善的文档，开发人员也可以在线找到有用的示例。Spec Explorer 非常强大，因为它可以从表示应用程序模型的非常简单的代码自动生成测试用例。目前 Spec Explorer 适用于 Visual Studio 2010 和 2012，微软没有为 2013 或 2015 版 Visual Studio 升级它。

##### 20.2.2 使用 Spec Explorer

安装 Spec Explorer 会在 Visual Studio 的“新建项目”屏幕中的“Test”子类别下添加项目模板“Spec Explorer Model”。这是开发基于模型的测试项目的起点。车库门控制器的完整应用由多个类组成，这些类表示应用程序的不同组件（例如 Control Device、Light Beam Sensor 等）。一个 Spec Explorer 解决方案由三个主要项目组成：

- Implementation：应用程序的代码
- Models：要分析的预期行为
- TestSuite：包含工具自动生成的测试用例的单元测试项目
