
## Windows Workflow Foundation 4

## WHAT'S IN THIS CHAPTER?

- The different types of workflows that can be created
- A description of some of the built-in activities
- How to create custom activities
- Overview of a workflow

This chapter presents an overview of the Windows Workflow Foundation 4 (referred to as Workflow 4 throughout the rest of this chapter), which provides a model to define and execute processes using a set of building blocks called activities. WF provides a Designer that, by default, is hosted within Visual Studio, and that allows you to drag and drop activities from the toolbox onto the design surface to create a workflow template.

This template can then be executed in a number of different ways, which we explain throughout the chapter. As a workflow executes, it may need to access the outside world, and there are a couple of methods that are typically used that allow you to do this. In addition, a workflow may need to save and restore its state, for example, when a long wait is needed.

A workflow is constructed from a number of activities, and these activities are executed at runtime. An activity might send an e-mail, update a row in a database, or execute a transaction on a back-end system. There are a number of built-in activities that can be used for general-purpose work, and you can also create your own custom activities and plug these into the workflow as necessary.

With Visual Studio 2010, there are now effectively two versions of Workflow — the 3.x version, which shipped with the .NET Framework 3, and version 4, which ships with the .NET Framework 4. This chapter concentrates on the latest version of Workflow — for details of the previous version see Chapter 57, “Windows Workflow Foundation 3.0,” which is available online.

While there is broad feature parity between the versions, there are many subtle differences. If you are using Workflow for the first time, we urge you to use the latest version; however, if you have already used version 3.x, there are some tips in Chapter 57 to assist you in moving on to Workflow 4.

We begin with the canonical example that everyone uses when faced with a new technology — Hello World.

## HELLO WORLD

Visual Studio 2010 contains built-in support for creating workflow projects for both the 3.x and version 4 of the frameworks, and when you open the New Project dialog you will see a list of workflow project types, as shown in Figure 44-1.

![](img/70ec1e507fa16a933b9a183760a019c9_1371_0.png)

FIGURE 44-1

Ensure that you select .NET Framework 4 from the version combo box, and then choose Workflow Console Application from the available templates. This will construct a simple console application that includes a workflow template and also a main program, which executes this template.

Next, drag a WriteLine activity from the toolbox onto the design surface so that you have a workflow that looks like the one shown in Figure 44-2.

![](img/70ec1e507fa16a933b9a183760a019c9_1371_1.png)

FIGURE 44-2

The WriteLine activity includes a Text property that you can set either on the design surface itself by simply entering text inline, or by displaying the property grid. Later in this chapter, we show you how to define your custom activities to use this same behavior.

The Text property is not a simple string — it’s actually defined as an argument type that can use an expression as its source. Expressions are evaluated at runtime to yield a result, and it is its textual result that is used as the input to the WriteLine activity. To enter a simple text expression, you must use double quotation marks — so if you are following along with this in Visual Studio, type “Hello World” into the Text property. If you omit the quotation marks, you will receive a compiler error, as without quotation marks this is not a legal expression.

If you build and run the program, you will see the output text on the console. When the program executes, an instance of the workflow is created in the Main method, which uses a static method of the WorkflowInvoker class to execute the instance. The code for this example is available in the 01_HelloWorld solution.

The WorkflowInvoker class is new to Workflow 4, and it lets you synchronously invoke a workflow. There are two other methods of workflow execution that execute workflows asynchronously, which you’ll see later in this chapter. Synchronous execution was possible in Workflow 3.x but was somewhat more difficult to set up, and there was a lot more overhead.

The synchronous nature of WorkflowInvoker makes it ideal for running short-lived workflows in response to some UI action — you could use a workflow here to enable or disable some elements of the UI. While it was possible to do this in Workflow 3.x, it was also more difficult to synchronously execute a given workflow instance.

## ACTIVITIES

Everything in a workflow is an activity, including the workflow itself. The workflow is a specific type of activity that typically allows other activities to be defined within it — this is known as a composite activity, and you’ll see other composite activities later in this chapter. An activity is just a class that ultimately derives from the abstract Activity class.

The class hierarchy is somewhat deeper than that defined for Workflow 3.x, and the main classes are defined in Figure 44-3.

![](img/70ec1e507fa16a933b9a183760a019c9_1372_0.png)

FIGURE 44-3

The Activity class is the root for all workflow activities and typically you will derive custom activities from the second tier. To create a simple activity like the WriteLine activity previously mentioned, you would derive from CodeActivity, as this class has just enough functionality for your write line clone to function. Activities that execute and return some form of a result should derive from the ActivityWithResult class — and note that it is preferable to use the generic Activity<TResult> class here as that has a strongly typed Result property.

Deciding which base class to derive from can be the main battle when constructing custom activities, and we show you examples in this chapter to assist with choosing the right base class.

In order for an activity to do something, it will typically override the Execute() method, which has a number of different signatures depending on the base class chosen. These signatures are shown in the following table.

| BASE CLASS | EXECUTE METHOD |
| :--- | :--- |
| AsyncCodeActivity | IAsyncResult BeginExecute(AsyncCodeActivityContext, AsyncCallback, object) void EndExecute(AsyncCodeActivityContext, IAsyncResult) |
| CodeActivity | void Execute (CodeActivityContext) |
| NativeActivity | void Execute (NativeActivityContext) |
| AsyncCodeActivity<TResult> | IAsyncResult BeginExecute(AsyncCodeActivityContext, AsyncCallback, object) TResult EndExecute(AsyncCodeActivityContext, IAsyncResult) |
| CodeActivity<TResult> | TResult Execute (CodeActivityContext) |
| NativeActivity<TResult> | void Execute (NativeActivityContext) |

Here you may notice that the parameter(s) passed into the Execute methods differ in that there are type-specific execution context parameters used. In Workflow 3.x, there was a single class used (the ActivityExecutionContext); however, in Workflow 4 we use different contexts for different classes of activity.

The main difference is that the CodeActivityContext (and by derivation the asyncCodeActivityContext) has a limited set of functionality compared with the NativeActivityContext. This means that activities deriving from CodeActivity and AsyncCodeActivity can do far less with their container. As an example, the WriteLine activity presented earlier only needs to write to the console. Therefore, it doesn't need access to its runtime environment. A more complex activity might need to schedule other child activities or communicate with other systems, in which case you would need to derive from NativeActivity in order to access the full runtime. We revisit this topic when you create your own custom activities.

Numerous standard activities are provided with WF, and the following sections provide examples of some of these together with scenarios in which you might use these activities. Workflow 4 uses three main assemblies: System.Activities.dll, System.Activities.Core.Presentation.dll, and System.Activities.Presentation.dll.

## If Activity

As its name implies, this activity acts like an If-Else statement in C#.

When you drop an If onto the design surface, you will see an activity, as displayed in Figure 44-4. The If is a composite activity that contains two child activities that are dropped into the Then and Else portions of the screen.

![](img/70ec1e507fa16a933b9a183760a019c9_1373_0.png)

FIGURE 44-4
