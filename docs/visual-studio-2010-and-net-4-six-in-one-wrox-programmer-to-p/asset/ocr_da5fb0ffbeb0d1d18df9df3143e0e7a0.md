# TABLE 11-2: Abstract Activity Classes

| CLASS | DESCRIPTION |
| :--- | :--- |
| Activity | The root class of the activity hierarchy. Its main responsibility is to provide an activity instance (and so workflow instance) identification, and support composite activity creation. |
| NativeActivity | This class is a base class for custom activities that implement execution logic using the `Execute(ActivityExecutionContext)` method, which has full access to the run-time's features. |
| CodeActivity | This class is a base class for creating a custom activity with imperative behavior defined with the `Execute(CodeActivityContext)` method, which gives access to variable and argument resolution and extensions. |
| AsyncCodeActivity | This class is a base class for asynchronous operations, and manages code activity execution from start to completion through the `BeginExecute` and `EndExecute` methods. |
| ActivityWithResult | These classes retrieve the value or type of an activity output argument. This argument can be accessed through the `Result` property. |

All classes in Table 11-2 derive directly from `Activity`. All activities except `Activity` have derived generic classes with results, such as, `NativeActivity<TResult>`, `CodeActivity<TResult>`, `AsyncCodeActivity<TResult>`, and `ActivityWithResult<TResults>`, respectively. They all have a `Result` property that retrieves an output argument with a type of `TResult`.

# Extensions

Extensions are object instances that can be accessed by both workflow activities and the host application. Extensions provide services to all the activities used in a workflow. Generally, these extensions are created and configured by the host and added to the `WorkflowApplication` instance managing the workflow. A typical application of extensions is sharing data among activities. For example, when several activities in a workflow use a database, the connection string information can be shared among activities through an extension. Extensions can be used to inject information into workflows (that is, can be used to implement the Dependency Injection design pattern for workflows). Connection string sharing is an example.

Extension classes do not have to be derived from a specific class like activities have; any class can be an extension.

+   > `InstanceStore` (declared in the `System.Runtime.Persistence` namespace) is used to persist the current state of the workflow and retrieve it from the store when needed. This extension plays a key role in the scalability of workflows. The workflow state can be persisted to a store, and the workflow instance can be unloaded from the memory while it is idle. If there is a massive amount of workflow instances, WF 4.0 can save system