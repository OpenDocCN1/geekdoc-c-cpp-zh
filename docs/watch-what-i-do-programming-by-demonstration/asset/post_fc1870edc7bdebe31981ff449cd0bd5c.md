
## A Workbench For Demonstrational Interfaces

general programming. Moreover, commercial products which include demonstrational aspects, such as Excel 4.0 with its autofill feature or NewWave 4.0 with its agents, are emerging in the mass market.

Even though each PBD system has been written from scratch, requiring tedious coding, most of these prototypes share common components among which we find high-level events, a trace recording feature and a machine learning mechanism. The AIDE project tries to provide the developer with an application-independent Smalltalk-based environment for quickly implementing PBD-aware applications. In the next section we describe the AIDEWORKBENCH. Then we provide an overview of SPIL, a general purpose object-oriented graphical editor built using this workbench, and gives examples of macros that can be created by demonstration. Finally, we discuss the way users can express their intentions in AIDE-based applications.

Interaction with an application's user interface generates a sequence of elementary mouse and keyboard operations, also called _low-level events_ (e.g. mouseMove, mouseButtonDown, keyPressed...). Until the AppleEvent architecture appeared, most applications directly determined their answer to a given stream of incoming events, thus preventing other applications from efficiently communicating with them. For example, the only way a macro recorder such as MacroMaker can control an application is by sending it low-level events. But in the new AppleEvent architecture, the application's user interface sends high-level AppleEvents via the AppleEvent Manager to the application's body for execution. This model of handling input is of great interest for general PBD systems. Indeed, a _high-level event_ (HLE) is a richer way of representing an application command (e.g. drawLineFrom: (17,55) to: (187,140)) than the corresponding stream of low-level events (here: mouseButtonDown, mouseMove, mouseMove, ..., mouseMove, mouseButtonUp). An HLE can be more easily manipulated by a learning algorithm, and does not solely rely on window coordinates (i.e. recording a low-level event such as a click on file "foo.bar" can only be executed again if the file icon's absolute coordinates stay the same). An _event manager_ receives HLEs coming from any application, therefore enabling cross-application trace recording, and can control applications by sending them HLEs.

The AIDEWORKBENCH is designed to help software developers integrate advanced macro recording capabilities into their applications. To do so, the developer has to conform to our model of handling input by sending AideEvents (HLEs of a specific format) to the AideEvent Manager (an event manager including an inference engine).

## Architecture of the AIDEWORKBENCH

Our architecture (see Figure 1) is close to the AppleEvent model in that an AIDE-based application is responsible for mapping a stream of low-level events to an AideEvent and sending it to the AideEvent Manager. The AideEvent Manager stores the HLE, merges it if necessary with other HLEs to form a higher-level event, checks if a macro should be invoked by this event (and does so if it is the case), and asks the application to perform the command associated with it. Up to this point, the dataflow is similar to the AppleEvent one. But in the AppleEvent model, the purpose of the AppleEvent Manager is to assist applications in resolving complex object specifiers, whereas the AideEvent Manager's goal is to create a program from a user trace by generalizing it. Thus, the dialog between the AIDE-based application and the AideEvent Manager is different when teaching or executing macros.

When in teaching mode (i.e. a macro is being recorded), the AideEvent manager asks the AIDE-based application to enrich the event with contextual information i.e. information providing semantics to an HLE. Thus, in a word processor, the context associated with the command for selecting a word could contain the word itself, its position from the beginning and the end of the line, its style, etc. Then the AideEvent manager looks for loops and generalizes HLEs.

When in macro execution mode the AideEvent manager gets generalized AideEvents from the definition of the macro, asks the AIDE-based application to return an instantiation of such an event (a "regular" HLE obtained from the generalized one, which the application can then execute), stores it, and passes it to the AIDE-based application for execution.

Figure 1. The Architecture of the AideWorkbench.

![](img/51caaf34f55bf35295cd6b52b928f8ff_408_0.png)

Figure 1. The Architecture of the AideWorkbench.

The dialog between an AIDE-based application and the AideEvent manager occurs by the exchange of AideEvents. These, AideMacros, the AideEvent Manager and the generalization process are described next.

### AideEvents

AideEvents form the heart of our system because they convey high-level information about the commands being executed. An AideEvent is a Smalltalk object with a name (describing the associated command), a sender (the application which generated it), and a set of arguments including parameters (used for doing and undoing the command) and contextual information (information about the state of the application after the event has been executed). Moreover, each event refers to specific methods defined in the sender's class, in order to execute/reverse, to generalize/instantiate itself, or to provide contextual information. AideEvents are reported to the AideEvent Manager by trigger methods implemented in the application. These methods are defined outside HLE records since their purpose is to create them.

```
AideEvent new
name: 'Resize'; "event name"
sender: aGraphicEditor; "application which generated this event"
doArgs: #(4 9 94 79); "arguments used by the doMth (new frame)"
undoArgs: #(4 9 54 29); "arguments used by the undoMth (old frame)"
contextArgs: #(90 70 9/5 7/2); "contextual information provided by the contextMth. Here, the new size and the ratio between the new size and the old size"
doMth: #resizeDo; "name of a method defined in the sender's class in charge of performing the command. In this example, resizing an object in the window"
undoMth: #resizeUndo; "name of a method defined in the sender's class responsible for reversing the command. In this case, restoring the object size"
generalizeMth: #resizeGen; "name of a method defined in the sender's class returning a generalized event by coalescing it with another one (overrides the default behavior)"
instantiateMth: #resizeInst; "name of a method defined in the sender's class returning an instantiation of a generalized event"
contextMth: #resizeCtx; "name of a method defined in the sender's class filling the contextArgs slot"
mergeMth: #resizeMrg; "name of a method defined in the sender's class that tries to merge this event with previous ones"
```

In this example, the trigger method would test whether an object handle is clicked, and if so, would draw a rubber-band rectangle until the mouse button is released. Then, it would generate an HLE where the do/undo args slots would be filled, and send it to the AideEvent Manager for processing.

AideEvents act in a very simple fashion: when they receive messages from the AideEvent Manager like do, undo, fillContextArgs, generalize or instantiate, they just call the appropriate method of the application.

Moreover, AideEvents can be composed of other AideEvents, thus allowing multiple level undo/redo and adding robustness to the inference engine. This idea of aggregate HLEs came from David Kosbie's model (see Chapter 22). For example, successively moving the same object will create a "global move" AideEvent from the object's original position to its last position, and this global event will contain elementary move AideEvents. This allows the user to adjust the position of an object after moving it, without disturbing the inference engine which will only take into account the "global move" HLE. AideEvents are executed and merged with the higher-level AideEvent until a non-mergeable event arrives. The way events are merged to form higher-level events is described by a method referenced in the HLE mergeMth slot and defined in the sender's class. We use the same kind of regular expression rules as in [Kurlander 90]:

- (select)*; select "merge select events"
- (move)*; move "merge move events operating on the same objects"
- (resize)*; resize "merge resize events operating on the same objects"
- x

### AideMacros as user-defined AideEvents

AideMacros are user-defined procedures operating on an ordered collection of arguments. We hardly differentiate between AideEvents and AideMacros. They both have a name, arguments, can be done and undone, etc. In fact, the AideMacro class is implemented as a subclass of AideEvent. Teaching a macro is initiated by choosing either the Record New Macro or Give Another Example menu options, giving a name, demonstrating the macro on a concrete example, and at last selecting the Stop Recording menu entry. In our system, the user may explicitly call a macro by selecting it in the application's "Macro menu", as well as associate an AideEvent with a macro. In this last case, the macro will be triggered each time the corresponding AideEvent is sent to the event manager, either before, after or instead of this HLE (whereas in Kosbie's architecture macros can
