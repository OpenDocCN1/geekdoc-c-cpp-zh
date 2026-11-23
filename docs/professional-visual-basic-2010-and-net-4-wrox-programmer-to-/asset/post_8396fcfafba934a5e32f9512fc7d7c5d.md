
## Declarative Programming with Visual Basic

### WHAT YOU WILL LEARN IN THIS CHAPTER

- Declarative programming in VB
- Using XAML to create a window
- XAML syntax
- Using XAML to declare a workflow

Declarative programming is the new buzzword for creating applications with .NET. It revolves around the concept that developers should define “what” is needed versus “how” to do it. The borders in many areas are a little unclear, however, and given that declarative programming is at the core of things like Windows Presentation Foundation (WPF), Silverlight, and Workflow Foundation (WF), it is worth discussing in some detail here.

This chapter focuses on using a more declarative way of defining applications. The idea is that you can use it to describe, for example, an element in your user interface, and then compile or include that definition with either a desktop, the Web, or even a version for another operating system.

Visual Basic has some declarative elements, such as the Handles clause and portions of LINQ, but Microsoft introduced a new language format called XAML that specifically targets declarative application development. It is designed around a standard known as the *Extensible Application Markup Language (XAML)*. This standard is pronounced “zamel” (rhymes with camel). It enables you to layer elements, and include elements such as colors and 3-D shapes.

With the introduction of XAML and the integration of XAML with Visual Basic for things like WPF, Silverlight, WF, and over time other technologies, you—as a Visual Basic developer—will be doing more and more declarative programming. In most cases, once you understand how XAML differs from and works with imperative languages like Visual Basic, you’ll find it easier to master XAML; and this chapter will help provide that common baseline for the XAML language.

Rather than just drop you into a topic such as WPF and hope you’ll pick up on XAML, this chapter will illustrate some simple examples of declarative programming. Many developers are introduced to XAML as part of working to master another technology such as Silverlight or WPF. However, this chapter will illustrate that XAML and to the information relayed by the message.

With Visual Basic you can declare that a given object instance is defined “with events.” At that point you might not know or care about all of the events the object may trigger, only that you are interested in one or more of those events. You can then take the next step and indicate that certain methods “handle” a specific event. Visual Basic’s inclusion of the `Handles` clause is a declarative construct. While you define what is being handled you are not concerned with the state of the event owner, you have no flow of execution concern for when the event will be handled.

New XAML developers often get hung up on this concept of “how.” In general, the basic idea is that you just need to accept that the plumbing to handle these declarative statements is in place. When it comes to the `Handles` clause, very few VB developers have an issue. However, as we move to a much larger footprint, an entire language syntax, the “how” question can become distracting if we don’t address it.

While it’s not important to know the exact implementation, having a general idea of how it might work tends to resolve these concerns. The same concept that is applied within Visual Basic for the `WithEvents` and `Handles` clauses, whereby your object defines an event and another object subscribes to that event, offers an interesting paradigm for declarative programming.

Consider how a declarative language might handle the situation where changes to the values X and Y trigger an update to the value of Z. You might imagine an event model that could be defined when creating bindings between the various elements X and Y, with a handler that sets Z appropriately. I’m not claiming this is the underlying implementation, but by considering declarative programming under this model, it is hoped that you can recognize “how it might work” and instead of focusing on the magic of declarations, focus on declaring your desired functionality.

As you’ll see when we consider applying styles or mapping values, the concept of “binding” has an all new importance. If you remember that a “binding” is similar to mapping event handlers for known plumbing within framework objects, you quickly see that binding becomes a focus of declarative programming. Instead of assigning values, you are binding the item which holds that value.

The good news is that XAML isn’t going to fully replace imperative languages anytime soon, despite supporters such as Chris Anderson (architect of WPF in .NET 3.0, who was famously quoted as wanting to register a Tech Ed session titled “XAML As A Better C#”). While some simple interfaces may be defined only in XAML, there will typically still be the need for an implementation layer made up of an imperative language. The combination of XAML with Visual Basic provides a much more productive and effective combination for getting things done than either one does in isolation.

When you create a new WPF or other XAML application project, you’ll find that you do so in the context of an imperative language (Visual Basic or C#). Your customer application logic, which often doesn’t have generic implementation plumbing, will still need an imperative implementation. However, you now have the option of binding these imperative code blocks with a declarative interface. These two aspects of your application logic are typically referred to as `code` (Visual Basic) and `markup` (XAML).

## USING XAML TO CREATE A WINDOW

Since the most common way to interact with XAML is as a Windows definition language, let’s create a simple window definition to put some of what we’d discuss in context. Most early WPF applications were built by hand or with tools such as XAMLpad that could output graphics as well as XAML. With the release of Visual Studio 2008, WPF, like the other .NET 3.0 technologies, gained a true IDE; and with the availability of Blend, a powerful design tool. The focus for WPF is now on creating applications with Visual Studio 2010 and potentially having a designer customize the design surface with Blend.

Because of the value of having generated XAML we’ll use Visual Studio to generate a baseline WPF application titled ProVB_XAML. Begin by using the File menu in Visual Studio 2010 and select the option to create a new project. Navigate to the new Visual Basic Window section of the New Project dialog, as shown in Figure 5-1.
