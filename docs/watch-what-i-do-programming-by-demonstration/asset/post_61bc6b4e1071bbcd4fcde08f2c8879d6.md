
- Keyboard Mapping: It is common these days for people to work on multiple hardware platforms. These platforms, unfortunately, usually sport incompatible keyboards, so that for instance the “Rubout” key on one keyboard is actually the “Delete” key on another. A common fix is for the end user to map certain keys so that the system converts them to other keys before the keystroke goes through the standard event processing. The difficulty here is that the method of declaring the mapping is often machine-specific, and then possibly application-specific, too. By exposing low-level events, this model allows end users to map keyboards using the same macro invocation techniques applied elsewhere — for example, the “Rubout” keystroke could invoke a (very simple) macro which issued a “Delete” keystroke instead.

- Program Testing: There are times when a programmer requires that a specific sequence of low-level events be issued on demand. For example, after creating a new widget, a programmer may use macros with low-level events for benchmarking and debugging the code.

There are three main issues facing any implementor of an Aggregate Event architecture:

- Structural Composition;
- Granularity; and
- Required Side Effects.

![](img/51caaf34f55bf35295cd6b52b928f8ff_461_0.png)

Of course, there are many other relevant issues — for instance, how are Aggregate Event arguments encoded, and how are Aggregate Events translated into a human-readable format? These questions, and others like them, are not specific to Aggregate Events, however, but apply to any high-level event architecture. In fact, the existing systems from Apple, Hewlett-Packard, and Microsoft all provide thoughtful solutions to these problems. As such, we will limit our discussion to issues regarding the infusion of multi-layered structure into the event history.

Figure 2. A simple multi-level, structured history resulting from drawing a rectangle in a graphical editor.

![](img/51caaf34f55bf35295cd6b52b928f8ff_462_0.png)

## Structural Composition

The first consideration when creating Aggregate Events is how to generate the structured links in the history. To illustrate, consider Figure 2, where the user of a graphical editor draws a new rectangle. She does so by entering low-level mouse events, which map into mid-level feedback events, which map into a high-level “Draw-Rectangle” event. These actions produce the flat event stream depicted in Figure 3.

Figure 3. The flat event stream which results from the actions in Figure 2.

```
Mouse-Down
Draw-Feedback
Mouse-Move
Resize-Feedback
...
Mouse-Move
Resize-Feedback
Mouse-Up
Replace-Feedback
Draw-Rectangle
```

As is, this event stream is nearly worthless — replaying it, for instance, if it did not just crash the editor, would generate one set of mouse movements, two feedback objects, and three new rectangles! Clearly, we must impose structure on this history.

As a first step, we can apply the fact that all events are sent through a common point — the system event dispatcher — thus enabling us to easily maintain a call

![](img/51caaf34f55bf35295cd6b52b928f8ff_463_0.png)

Figure 4. The call graph imposes some, but not enough, structure on the flat history of Figure 3.

graph such as in Figure 4. This indicates, for example, that the “Mouse-Down” event handler issued the “Draw-Feedback” event. With this information, the system can infer that either, but not both, of these events could be included when replaying the history. Unfortunately, a call graph alone does not provide enough structure. Figure 4, for instance, still requires links indicating that the “Draw-Feedback” and “Resize-Feedback” events are components of the “Draw-Rectangle” event. Inferring these links, in fact, is the focus of our present research.

To that end, we are developing a suite of techniques that application developers can use to gather the missing component links. Briefly, one such technique is based on dependency analysis, wherein the application provides sufficient information for the system to infer, for example, that the “Resize-Feedback” event subsumes the preceding “Draw-Feedback” event. Adding these new links to the call graph results in a complete structure, such as in Figure 5.

![](img/51caaf34f55bf35295cd6b52b928f8ff_463_1.png)

Figure 5. Adding dependency links (the horizontal arrows in this diagram) to the call graph of Figure 4 provides enough structure of the event stream so that history-based mechanisms (such as Undo, and macro facilities) can determine which events should be suppressed when others are issued.

Another mechanism under consideration is an Aggregate Event shell. By this method, when an application begins processing component events of a future Aggregate Event, it creates a shell for that event. As the component events are processed, they are linked to the shell. For example, when the graphical editor processes “Resize-Feedback” events, it is aware that these events will eventually be part of a higher-level event, but it does not know which higher-level event, so it creates a generic shell which temporarily claims the feedback events. When the expected event (in this case the “Draw-Rectangle” event) finally occurs, the editor associates the event with the shell. These along with other techniques we are developing should simplify, and sometimes even eliminate, the structural composition problem.

## Granularity

The next question regards the granularity of Aggregate Events — that is, which application function calls are appropriate candidates for Aggregate Events? Including too few will not take full advantage of the architecture, whereas including too many will overwhelm the system’s time and space resources. To a first degree, we propose a solution suggested in the MIKE system [Olsen 88] and also embraced by Apple Events: high-level events should correspond to those actions which users may wish to undo. The distinction, however, is that the application developer should consider this in the context of multi-level undo. In the future, we hope to provide more concrete guidelines for interpreting this metric.

## Required Side Effects

Perhaps the most insidious problem facing Aggregate Events is required side effects. Returning to the example in Figure 2, consider the mid-level feedback events. Collectively, these have the side-effects of drawing, resizing, and erasing a feedback object. Moreover, when replaying this history, if the system issues the high-level “Draw-Rectangle” event, the mid-level side effects will not occur. This is exactly as it should be. However, let us now presume the following of the graphical editor:

- As part of its function, the “Mouse-Down” event handler sets a global variable, “Mouse-Down-Posn”, to the position of the click; and
- The “Draw-Rectangle” event handler accepts one vertex as an argument, but it reads the opposite vertex from the global variable “Mouse-Down-Posn.”

Although this strategy seems reasonable, and works just fine in conventional systems, it leads to pathological behavior in a high-level event architecture. If the "Draw-Rectangle" event is issued apart from its component events, as would likely occur during playback of this history, the "Mouse-Down" event never occurs, and so its required side effect — the setting of "Mouse-Down-Posn" — also never occurs. Thus, "Draw-Rectangle" will use the previous value of this variable! Of course, the results of this action are poorly-defined and unacceptable in any case.

The simplest strategy for dealing with this situation is to forbid it from occurring (as a matter of policy, that is). This is the strategy employed by all existing high-level event architectures. In Apple Events, for example, application developers are required to factor their applications into the user interface component and the code that responds to user actions. This entails separating all code for the two parts, and then communicating between them strictly via Apple Events. This idea is expressed in NewWave as separating code into a low-level "action processor" and a higher-level "command processor."

Although this strategy is effective, it also places a heavy burden on application developers. We are presently pursuing two means of reducing that burden. First, we are developing an Aggregate-Event-friendly widget set — applications based on these widgets will be factored and will correctly process Aggregate Events, at least to one level above the widgets. Second, we are developing techniques to detect required side effects, and then to provide for their (semantically correct) execution during macro playback. In the near-term, however, we will require application developers to do their own factoring above the widget level.

There are many other interesting issues to consider. For example, what sort of user interface (and programmer interface, for that matter) should be placed atop the proposed architecture? Also, what are the precise semantics of the links in the structured history? And in what additional ways can this approach benefit PBD technology? We are actively pursuing these and other issues.

## Other Issues

Aggregate Events serve as the basis for KATIE [Kosbie 93], a new architecture for improved system-wide, event-based macro facilities. KATIE is being developed by the first author as part of his doctoral dissertation at Carnegie Mellon University. As such, the model is in a "fluid" state presently. As stated, the pre-

## State of the Work
