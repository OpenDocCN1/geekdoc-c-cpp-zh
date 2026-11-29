these secondary methods can be just as ambiguous. For example, when using a grid to align two objects, should a system infer that the objects are positioned at a grid unit (X, Y), or aligned relative to one another? If a menu command is chosen, does the system record the action of selecting the operation as part of the demonstration?

Having recognized this problem, some systems will employ interactive techniques such as snap-dragging [Bier 86] and semantic gravity points [Lieberman 92b] to disambiguate mouse input, instead of using a secondary method. Interaction techniques which can be used while the mouse action is taking place may provide a more natural and effective solution, since they allow the user to indicate intent in a way which does not disrupt them from their primary task.

One such technique is voice input. This chapter highlights an experimental extension to the Mondrian system described in Chapter 16. It explores the potential of voice input as a convenient means for disambiguating intent by allowing users to control how the system interprets their mouse actions.

# Voice Input's Role

Voice input has been incorporated into the system as an additional input mechanism. Interface tools for drawing and object manipulation are invoked using the mouse. Voice input allows users to control how the system interprets their actions by issuing interactive audio advice called voice commands [Articulate 90] while the current mouse operation is taking place. Voice commands are pre-defined descriptions of how a mouse action should be interpreted and contain information which the system uses to modify its execution.

Figure 1. A sequential draw and alignment operation.

![](bbox=[0.32, 0.68, 0.92, 0.77])

Typical uses of voice input have included tasks which replace mouse commands altogether. Users will issue a voice command to close a window rather than clicking its close box or for selecting menu items and icons in the same manner. While operations such as these provide an alternative to mouse interaction, they do not utilize the full range which multimodal input devices can accommodate. Maulsby's proposed use of audio, as a tool for giving verbal hints about what