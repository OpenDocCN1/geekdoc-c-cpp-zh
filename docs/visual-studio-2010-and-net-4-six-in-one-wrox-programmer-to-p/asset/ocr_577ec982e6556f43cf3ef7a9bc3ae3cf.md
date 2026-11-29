with matching semantics of a particular WF 3.5 activity. The overview indicates this functional matching.

# Primitive Activities

These activities provide you with primitive operations such as assignment, method invocation, delay, output messages, and so on.

Table 11-3 summarizes the primitive activities you can find in the activity library.

# TABLE 11-3: Primitive Activities

| ACTIVITY | DESCRIPTION |
|---|---|
| Assign | This activity sets workflow argument or variable values from within a workflow. Use the `To` property to define the argument or variable to set, and the `Value` property to specify the value. |
| Assign<T> | This is the generic form of the `Assign` activity. You can specify the type of argument or variable to set. |
| Delay | This activity creates a timer for a specific duration. When the activity's timer expires, the `Delay` activity completes its execution. You can use the `Duration` property to set the `TimeSpan` of the timer. |
| InvokeMethod | This activity calls a public method of a specified object or type. You can use the `TargetType`, `TargetObject` and `MethodName` properties to set up the object and method to invoke. You can pass `GenericTypeArguments` and `Parameters` to the method. Set the `RunAsynchronously` flag to true to run the method in a background thread. |
| WriteLine | This activity writes a specified string to a specified `TextWriter` object. Use the `Text` property to set the string to write to the output. Leave the `TextWriter` property empty if you want to write the string to the default output; otherwise, set it to the intended `TextWriter` object. |

Except for `Delay`, all activities in Table 11-3 are new. In WF 3.5 you can implement the other activities simply by defining `CodeActivity` instances.

In WF 4.0 you can easily define your own primitive activities by creating new activities inheriting from `System.Activity.CodeActivity`.

# Flow Control Activities

All activities belonging to this category are composite activities nesting child activities in their body. The parent activity has a predefined control flow determining how child activities are executed.

Table 11-4 summarizes the flow control activities defined in WF 4.0, describing their semantics.