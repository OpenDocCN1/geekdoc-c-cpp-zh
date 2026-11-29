

在对车库门控制器应用程序进行建模时，在状态机最终呈现出模型预期的形态之前，经历了多次“试错”过程。Spec Explorer 假定使用者具备一定的 .NET 语言（我们使用了 C#）以及 Visual Studio 环境的熟悉度。这可能在首次使用 Spec Explorer 时构成障碍。团队总共花费了 28 小时来完成车库门示例。

### 20.2.2.1 实现

对于车库门控制器的实现，我们创建了应用程序的简化版本：整个程序浓缩在一个名为 GarageDoorImplementation 的类中，该类包含各种事件（例如，ControlDevice_ButtonPressed）和动作：

```csharp
using System;

namespace GarageDoorMBT.Implementation
{
    public class GarageDoorImplementation
    {
        private static MotorState _state;

        #region Events

        public static void ControlDevice_ButtonPressed()
        {
            switch (_state)
            {
                case MotorState.Going_Up:
                    StopMotorUp();
                    break;

                case MotorState.Going_Down:
                    StopMotorDown();
                    break;

                case MotorState.Stopped_While_Up:
                    StartMotorUp();
                    break;

                case MotorState.Stopped_While_Down:
                    StartMotorDown();
                    break;

                case MotorState.Stopped_End_Up:
                    StartMotorDown();
                    break;

                case MotorState.Stopped_End_Down:
                    StartMotorUp();
                    break;

                case MotorState.Stopped:
                    StartMotorUp();
                    break;
            }
        }

        public static void TrackEndUpSensor_EndReached()
        {
            if (_state == MotorState.Going_Up)
                StopMotorEndUp();
        }

        public static void TrackEndDownSensor_EndReached()
        {
            if (_state == MotorState.Going_Down)
                StopMotorEndDown();
        }

        public static void LightBeam_BeamInterrupted()
        {
            if (_state == MotorState.Going_Down)
            {
                StopMotorDown();
                StartMotorUp();
            }
        }

        public static void ObstacleSensor_ObstacleEncountered()
        {
            if (_state == MotorState.Going_Down)
            {
                StopMotorDown();
                StartMotorUp();
            }
        }

        #endregion Events

        #region Actions

        private static void StopMotorUp()
        {
            _state = MotorState.Stopped_While_Up;
        }

        private static void StopMotorDown()
        {
            _state = MotorState.Stopped_While_Down;
        }

        private static void StopMotorEndUp()
        {
            _state = MotorState.Stopped_End_Up;
        }

        private static void StopMotorEndDown()
        {
            _state = MotorState.Stopped_End_Down;
        }

        private static void StartMotorUp()
        {
            _state = MotorState.Going_Up;
        }

        private static void StartMotorDown()
        {
            _state = MotorState.Going_Down;
        }

        #endregion Actions

        public override string ToString()
        {
            string format = "[S{0}] Motor State => {1}";
            return String.Format(format, (int)_state, _state.ToString()).Replace("_", " ");
        }
    }
}
```

相比之下，完整版的车库门控制器应用程序由代表应用程序不同组件的几个类组成（例如控制设备和光束传感器）。就 Spec Explorer 和基于模型测试而言，我们可以省略这些组件中的大部分，仅关注应用程序的状态行为。

模型的事件/转换（在实现类中）必须定义为静态方法；相同的方法将作为“规则”出现在 Model 类中。

注意：ToString() 方法在 Explorer（状态机）图中特别有用，它应该返回一个表示应用程序当前状态的字符串。

GarageDoorModelState 类是应用程序实际状态的占位符：

```csharp
namespace GarageDoorMBT.Implementation
{
    public struct GarageDoorModelState
    {
        public MotorState State;
    }

    /// <summary>
    /// 枚举，代表电机的可能状态
    /// </summary>
    public enum MotorState
    {
        Going_Up = 1,
        Going_Down = 2,
        Stopped_While_Up = 3,
        Stopped_While_Down = 4,
        Stopped_End_Up = 5,
        Stopped_End_Down = 6,
        Stopped = 7, // 电机未知状态
    }
}
```

### 20.2.2.2 Spec Explorer 模型

Model（GarageDoorModel）类包含应用程序的预期行为。它是 Implementation 类的抽象。该类包含 Spec Explorer 将用于生成状态机的所有规则。这些规则以 [Rule] 特性标记，并以与 Implementation 类中相同的签名呈现为静态方法。

```csharp
using GarageDoorMBT.Implementation;
using Microsoft.Modeling;

namespace GarageDoorMBT.Models
{
    public static class GarageDoorModel
    {
        // Model state
        public static GarageDoorModelState GarageDoor =
        new GarageDoorModelState()
        {
            State = MotorState.Stopped
        };

        [Rule]
        public static void ControlDevice_ButtonPressed()
        {
            switch (GarageDoor.State)
            {
                case MotorState.Going_Up: // S1
                    GarageDoor.State = MotorState.Stopped_While_Up; // S3
                    break;

                case MotorState.Going_Down: // S2
                    GarageDoor.State = MotorState.Stopped_While_Down; // S4
                    break;

                case MotorState.Stopped_While_Up: // S3
                    GarageDoor.State = MotorState.Going_Up; // S1
                    break;

                case MotorState.Stopped_While_Down: // S4
                    GarageDoor.State = MotorState.Going_Down; // S2
                    break;

                case MotorState.Stopped_End_Up: // S5
                    GarageDoor.State = MotorState.Going_Down; // S2
                    break;

                case MotorState.Stopped_End_Down: // S6
                    GarageDoor.State = MotorState.Going_Up; // S1
                    break;

                case MotorState.Stopped: // S7
                    GarageDoor.State = MotorState.Going_Up; // S1
                    break;
            }
        }

        [Rule]
        public static void TrackEndUpSensor_EndReached()
        {
            Condition.IsTrue(GarageDoor.State == MotorState.Going_Up);
            if (GarageDoor.State == MotorState.Going_Up) // S1
                GarageDoor.State = MotorState.Stopped_End_Up; // S5
        }

        [Rule]
        public static void TrackEndDownSensor_EndReached()
        {
            Condition.IsTrue(GarageDoor.State == MotorState.Going_Down);
            if (GarageDoor.State == MotorState.Going_Down) // S2
                GarageDoor.State = MotorState.Stopped_End_Down; // S6
        }

        [Rule]
        public static void LightBeam_BeamInterrupted()
        {
            Condition.IsTrue(GarageDoor.State == MotorState.Going_Down);
            if (GarageDoor.State == MotorState.Going_Down) // S2
                GarageDoor.State = MotorState.Going_Up; // S1
        }

        [Rule]
        public static void ObstacleSensor_ObstacleEncountered()
        {
            Condition.IsTrue(GarageDoor.State == MotorState.Going_Down);
            if (GarageDoor.State == MotorState.Going_Down) // S2
                GarageDoor.State = MotorState.Going_Up; // S1
        }
    }
}
```

### 20.2.2.3 协调文件

协调（.cord）文件是 Spec Explorer 模型项目中最重要的部分。它包含状态机和将自动生成的测试用例的定义（以脚本形式）。它由 Main 块组成；在此，开发人员指定包含哪些规则（来自实现类，在本示例中全部包含），以及额外参数，如生成测试用例的路径和命名空间。machine 块代表应用程序的模拟行为。Machines 可用于生成状态机图和/或测试用例。Machines 可以描绘整个应用程序（参见 machine GarageDoorModel）或特定的转换（参见 machine CustomScenario）。

```
// This is a Spec Explorer coordination script (Cord version 1.0).
// Here is where you define configurations and machines describing the
// exploration to be performed.

using GarageDoorMBT.Implementation;

// Contains actions of the model, bounds, and switches.
config Main
{
    // Use all actions (rules) from the implementation class
    action all GarageDoorMBT.Implementation.GarageDoorImplementation;

    switch StepBound = none;
    switch PathDepthBound = none;
    switch StateBound = 250;

    switch TestClassBase = "vs";
    switch GeneratedTestPath = "..\\GarageDoorMBT.TestSuite";
    switch GeneratedTestNamespace = "GarageDoorMBT.TestSuite";
    switch TestEnabled = false;
    switch ForExploration = false;
}

// Model for simulating simple operations
machine GarageDoorModel() : Main where ForExploration = true
{
    construct model program from Main
    where scope = "GarageDoorMBT.Models.GarageDoorModel"
}

machine CustomScenario() : Main where ForExploration = true
{
    //Omitting the parenthesis for an action invocation
    //is equivalent to setting all its parameters to _(unknown).
    (ControlDevice_ButtonPressed; ControlDevice_ButtonPressed;
    ControlDevice_ButtonPressed; ControlDevice_ButtonPressed;
    ControlDevice_ButtonPressed)*
}
```

