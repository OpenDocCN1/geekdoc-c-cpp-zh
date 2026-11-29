# # Recipe: Creating a Pull Control

Imagine a cord at the top of your screen. Pull it hard enough, and it rings a bell or otherwise triggers some sort of event, via a control target-action mechanism. For example, it could roll out a secondary view, start a download, or begin video playback. Recipe 2-8 builds a control that resembles a ribbon. The control updates clients when the interaction, which must start on top of the “ribbon,” pulls down far enough to trigger a request. The ribbon winds itself back up afterward, preparing for the next interaction.

Figure 2-7 shows the control built by this recipe, which is attached in this case to the bottom of a secondary view. Tugs bring the view into place and return it offscreen when finished.

![](bbox=[0.27, 0.31, 0.68, 0.76])

Figure 2-7 The ribbon control must be tugged a minimum distance before it triggers and winds back up. Each success sends out a value-changed message to its target-action clients.