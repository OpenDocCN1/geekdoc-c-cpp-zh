

```csharp
namespace SP
{
    [Feature]
    class Credits
    {
        static Set<int> window = new Set<int>(0);
        static int maxId = 0;
        static Map<int,int> requests = Map<int,int>.EmptyMap;

        [Action("RegSetup(m,c)")]
        [Action("RegWork(m,c)")]
        static void Reg(int m, int c)
        {
            requests = requests.Add(m, c);
            window = window.Remove(m);
        }

        [Requirement("Section ... : Message IDs must not be repeated")]
        static bool RegEnabled(int m) { return window.Contains(m); }

        [Requirement("Section ... : Requested credits must be > 0.")]
        static bool RegEnabled(int m, int c) { return c > 0; }

        [Action("ResSetup(m,c)")]
        [Action("ResWork(m,c)")]
        public static void Res(int m, int c)
        {
            for (int i = 1; i <= c; i++) window = window.Add(maxId + i);
            requests = requests.RemoveKey(m);
            maxId = maxId + c;
        }

        [Requirement("Section ... : Must be a pending credit request")]
        static bool ResEnabled(int m) { return requests.ContainsKey(m); }

        [Requirement("Section ... : Must not grant more credits than requested")]
        static bool ResEnabled(int m, int c) { return requests[m] >= c; }

        [AcceptingStateCondition]
        static bool IsAcceptingState() { return requests.IsEmpty(); }

        [StateInvariant("Section ... : Client must have enough credits")]
        static bool ClientHasEnoughCredits()
        {
            if (requests.Count == 0) return window.Count > 0;
            else return true;
        }
    }
}
```

terms) 在组合动作时被考虑，而不是方法（C# 代码）。第 14.3 节（下文）详细解释了动作是如何组合的。

动作 RegSetup(m, c)，其中 m 是消息 ID，c 是请求的信用数，其更新规则由方法 Reg 给出，该规则在状态变量 requests 中记录 m 有未决的 c 信用请求，并从窗口中移除 m。该更新规则的守护由两个名为 RegEnabled 的谓词（布尔方法）的合取定义（回顾，动作方法仅在所有启用条件为真时才启用）。第一个谓词要求 m 出现在窗口中，第二个谓词要求 c 为正。

与每个谓词关联的 Requirement 特性在模型程序与自然语言文档中的相应章节或段落之间建立了联系，并激励将启用条件拆分为两个谓词，而不是仅一个谓词。

动作 ResSetup(m, c)，其中 m 是消息 ID，c 是授予的信用数，其更新规则由动作方法 Res 给出。它向窗口添加新 ID 集合 {maxId + 1, ..., maxId + c}，如果 c 为零则该集合为空，记录新的最大 ID 为 maxId + c，并从待处理请求映射中移除 m。如果 m 是未决请求，且授予的信用数不超过请求的信用数，则该动作启用。

### 接受状态

识别没有待处理请求的状态很有用。从客户端的角度来看，这些是服务器稳定的状态；也就是说，服务器未在处理请求。信用模型程序的所有接受轨迹都必须以接受状态结束。

### 状态不变式

信用算法的一个重要属性是客户端不得饿死。换句话说，绝不应该出现客户端信用耗尽且无法发送进一步请求的情况。这并不意味着服务器在每个响应中都必须向客户端授予至少一个信用。可能客户端有待处理请求，这些请求最终会向客户端授予更多信用。因此，状态不变式是：如果没有待处理请求，则窗口必须非空。

### 探索

这里自然会产生一个问题：图 14.1 中的模型程序是否存在不安全状态，即从初始状态可达且违反状态不变式的状态。如果是这种情况，则应修改模型程序。

为了探索信用模型程序，我们使用一个有限状态机（FSM）模型程序，它将信用模型程序限制为有限状态集（参见

```
FSM(0, AcceptingStates(0),
Transitions t([0, RegSetup(0, 0, 0), 0), t(0, RegSetup(0, 1), 0),
t(0, ResSetup(0, 0), 0), t(0, ResSetup(0, 1), 0)),
Vocabulary ("ReqWork", "ReqWork"))
```

图 14.2. 信用模型的参数限制场景。

![](img/7e12713effe728945bb223d2587b52e8_246_0.png)

图 14.3. 图 14.1 和 14.2 中模型程序的组合。状态 2 违反图 14.1 中的状态不变式。

图 14.2）。FSM 禁用所有工作动作，并为 Setup 动作中的消息 ID 和信用提供具体参数域。我们可以将信用模型程序与 FSM 组合。生成的有限状态机如图 14.3 所示。我们可以看到状态 2 是不安全的，因为从状态 1 的动作 ResSetup(0, 0) 的更新规则会移除所有待处理请求且不添加任何信用，因此客户端无法发送进一步请求。

我们需要加强响应动作的启用条件，使得如果没有待处理请求且窗口为空，则授予的信用数必须至少为一。我们通过向信用模型添加额外的启用条件来实现这一点。

```
[Requirement("Section ... : Client must have enough credits")]
static bool ResEnabled1(int m, int c)
{
return requests.Count > 1 || window.Count > 0 || c > 0;
}
```

请注意，如果窗口为空且未授予任何信用，则在检查此启用条件时必须至少有两个待处理请求，因为响应动作的更新规则将移除其中一个请求。

```
FSM(0, AcceptingStates(0),
Transitions (t(0, ReqSetup(0, 2), 0), t(0, ReqSetup(1, 2), 0),
t(0, ResSetup(0, 0), 0), t(0, ResSetup(0, 1), 0), t(0, ResSetup(0, 2), 0),
t(0, ResSetup(1, 0), 0), t(0, ResSetup(1, 1), 0), t(0, ResSetup(1, 2), 0)),
Vocabulary("ReqWork", "ResWork")))
```

图 14.4. 信用模型程序的另一个场景 CreditsScenario2。消息 ID 为 0 和 1。请求请求两个信用。响应最多授予两个信用。

![](img/7e12713effe728945bb223d2587b52e8_247_0.png)

图 14.5. 图 14.4 中场景与修改后的信用模型程序的组合。

让我们考虑另一个场景，该场景允许使用两个消息 ID，并假设客户端始终请求两个信用，而服务器最多授予两个信用（参见图 14.4）。该场景与修改后的信用模型程序组合的完整探索如图 14.5 所示。

## 14.2.2 消息参数

识别那些可从模型程序状态推导出有限域的动作参数域很有用。这些域可用于使模型程序可探索。回顾，要使模型程序可探索，所有动作参数都必须具有有限域。例如，查看信用模型程序，我们可以看到服务器的所有响应都必须具有存在于 `requests` 映射中的消息标识符。此外，服务器授予的所有信用必须介于零和客户端请求的最大信用之间。我们将这些派生参数域作为另一个特性模型程序添加到 SP（参见图 14.6）。

请注意，此特性没有自己的状态变量。它是信用特性模型程序的*依赖特性*。我们也可以直接在图 14.1 的信用特性模型程序中添加注释，但将依赖特性保持分开对于可读性以及以后在组合中使用很有用。在某些情况下，不需要依赖特性，可以省略。

```
namespace SP
{
	[Feature]
	class MessageParameters
	{
		[Action("ReqSetup(m,c,_)")]
		[Action("ReqWork(m,_,_)")]
		static void Req([Domain("*")]int m, [Domain("*")]int c) {}
		static Set<int> M() { return Credits.requests.Keys; }
		static Set<int> C()
		{
			if (Credits.requests.Values.IsEmpty)
				return Set<int>.EmptySet;
			else
			{
				int maxCredits = Credits.requests.Values.Minimum();
				Set<int> res = Set<int>.EmptySet;
				for (int c = 0; c <= maxCredits; c++) res = res.Add(c);
				return res;
			}
		}

		[Action("ReqSetup(m,_)")]
		[Action("ReqWork(m,_,_)")]
		static void Req([Domain("Req*")]int m) {}
		static Set<int> ReqM() { return Credits.window; }

		[Action]
		static void Cancel([Domain("Cancel*")]int m) { }
		static Set<int> CancelM() { return Credits.requests.Keys; }
	}
}
```

图 14.6. 消息参数。

## 14.2.3 取消特性

协议的取消特性使客户端能够取消已发送到服务器的请求。为了取消之前发送的消息 ID 为 k 的请求，客户端向服务器发送一个 Cancel 请求，该请求通过在消息中包含 ID k 来标识要取消的请求。取消请求是一种“元”请求，因为它不触发其自身的响应，除了 k 之外没有单独的 ID，

