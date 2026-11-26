
Workflow Foundation is actually a programming model, engine, and toolset designed for building workflow-enabled software for Windows. As a programming model, Workflow Foundation provides developers with a model-driven toolset that can take their development to a higher level and it also adds a certain graphical angle to it (see Figure 15-1).

![](img/39df14430831d855c0b5afca90612649_410_0.png)

FIGURE 15-1

This graphical angle is one of the keys to success with Workflow Foundation. It allows you to be able to see the logic, or flow if you will, then be able to drill into each step and add the function (business logic) behind it. After you build a Workflow Foundation process, you are essentially left with an assembly that will need a host in order to be fully functional. This is where SharePoint comes in. Workflow Foundation does not provide management tools, executables, an installer, or the typical items that you would need to have a stand-alone application. You need a place to host this functionality — a host that is responsible for managing the functions and hydrating and dehydrating — loading from disc to memory or from memory to disc, respectively. You will also need basic task management and reporting. Thus you really need products like SharePoint to provide the plumbing. SharePoint can act as an appropriate host for workflows you build to run in or against SharePoint 2010.

## Understanding WF and SharePoint as a Host

Now that you understand the relationship of Workflow Foundation to SharePoint, you should also understand the host that will execute and manage the processes you build. Within SharePoint, Microsoft provides a Workflow Foundation runtime engine that is responsible for the execution of all workflows. This runtime engine allows workflows to remain active for long periods of time, which will be required for many human-based (as opposed to system-based) workflows.

The SharePoint host enables all processes to survive resets and reboots. The runtime engine also handles the plumbing of a normal workflow service so you do not have to code it yourself. These runtime services can be such things as state management, process tracking and loading, and unloading workflows to and from memory. Loading and unloading to and from memory is especially necessary in long running workflows because you do not want every instance of every process staying resident in memory. When a process is waiting for user input, the runtime services will unload that workflow from memory and persist the data to the SharePoint database. When the workload needs to be acted upon, the engine will load the instance into memory so that the instance can handle the event as needed. So even though your use of workflow in SharePoint may be significant, the number of actual workflows in memory at any given time will be smaller and thus actually use fewer system resources.

The SharePoint workflow host executes its workflows in one of two places. Where the execution takes place depends on what activity is being processed. If a workflow is awaiting some form of user input, the workflow will be executing on the web front end where that user input is taking place. If the workflow is in a delay state from a pause for duration or other similar context, the workflow will be executed by the SPTimer Service. With SharePoint 2010 you can specify a server where the SPTimer service will run. The flexibility in the timer service allows for more granularities in your SharePoint workflow architecture, including the dedication of a specific server to be your workflow server. In high-use environments dedicating a workflow server may be a wise use of resources. Figure 15-2 shows the settings for the workflow timer service. To get to this screen navigate to Central Administration > System Settings > Services on this server > Microsoft SharePoint Foundation Workflow Timer Service.

![](img/39df14430831d855c0b5afca90612649_411_0.png)

FIGURE 15-2

## Understanding Workflow Types: Declarative and Compiled

Now you understand how SharePoint uses Workflow Foundation and acts as a host to workflows. Next, you need to understand the basic workflow types that SharePoint will have. SharePoint has two basic categories of workflow:

- Compiled
- Declarative

A compiled workflow is one that is typically built with Visual Studio, and is end to end a precompiled DLL that SharePoint hosts. Compiled workflows may still contain conditions and actions much as a declarative workflow does; however, compiled workflow authors can also insert custom code and calls to other systems that may be necessary to ensure proper function of their workflows. This compiled nature is an important distinction from the declarative workflow, which is deployed as an Extensible Object Markup Language (XOML) file and compiled each time an instance of the workflow is started. Similarities exist between the two types of workflow and you may not be able to tell one from the other as a regular participant in the workflow itself. Each will consist of forms, inputs, and outputs, just like other workflows.

With SharePoint 2010, the workflows are those of a new generation called declarative. Most of this chapter discusses this declarative side of SharePoint workflows. Declarative workflows may sound complicated but don’t be confused. Declarative programming can be thought of as specifying the “what” without the “how.” Declarative programming is about statements of the work involved to go get some document or a list item value. You don’t specify what document or list item. Those values are specified at a later time. Declarative programming shows up all over the place and not just in SharePoint.

Take a basic SharePoint out-of-the-box Approval workflow (Figure 15-3). You can see that no specific details are called out; rather, parameters like Parameter: Duration Units are used. The details are specified at association or run time.

![](img/39df14430831d855c0b5afca90612649_412_0.png)

This declarative nature of workflow is one of the big benefits of SharePoint workflow. Declarative workflow makes everything reusable and significantly more configurable.

### UNDERSTANDING CONDITIONS AND ACTIONS: THE CORE OF SHAREPOINT WORKFLOW

A typical workflow has these components:

- Association form
- Initiation form
- Task form
- Variables
- Conditions
- Actions

Not all of this will make sense right away, but by the end of this chapter you should understand. Each component is explained at some level in the next sections.

At this point you should understand the basics of the SharePoint workflow plumbing and you should understand what different components make up a workflow in SharePoint. To take the next steps you’ll need to be familiar with a new set of terms and understand how they affect your workflow. In this section, you learn all about these new terms. First you need to know that workflows have many pieces but the keys that make them functional in SharePoint 2010 are conditions and actions.

You can think of SharePoint conditions and actions as “if-then” statements. A condition is your “if statement,” and an action is your “then statement.” Take a look at how conditions and actions are exposed to you in various workflow design surfaces (Figures 15-4 through 15-7).

![](img/39df14430831d855c0b5afca90612649_413_0.png)

FIGURE 15-4

![](img/39df14430831d855c0b5afca90612649_413_1.png)

![](img/39df14430831d855c0b5afca90612649_413_2.png)

FIGURE 15-6

FIGURE 15-5

![](img/39df14430831d855c0b5afca90612649_414_0.png)

FIGURE 15-7

When you think of building these series of statements, perhaps you can liken them to another familiar surface you probably have used at one time or another, the Microsoft Outlook rules interface shown in Figure 15-8.

In Microsoft Outlook, you can set up rules for your inbox that say, in effect, “if an e-mail is received and the e-mail has me on the CC line, then move that e-mail into the CC folder.”

Compare this to a condition action in SharePoint workflow in Figure 15-9.

![](img/39df14430831d855c0b5afca90612649_414_1.png)

FIGURE 15-8

![](img/39df14430831d855c0b5afca90612649_414_2.png)

FIGURE 15-9
