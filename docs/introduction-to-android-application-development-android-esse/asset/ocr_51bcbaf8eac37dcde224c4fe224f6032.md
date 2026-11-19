Wireframes typically do not involve details such as color, images, or typography. Like sketches, you can create wireframes on paper or on a whiteboard, with a little more attention to accuracy and detail. You may even want to consider using a software program for designing your wireframes.

# Design Comps

A design comp is a high-fidelity mock-up of an application's layouts. Usually, it would be created in a graphic design program. In a design comp, your application's identity should be taken seriously, as this is usually the stage where major decisions on the branding of an application are made. You may even want more than one design comp created, to allow you to choose the one that best communicates your application's identity. A design comp is created prior to finalizing the design and identity, and prior to spending a great amount of time coding the design.

![](bbox=[0.1, 0.4, 0.13, 0.44])

> **Tip**
> 
> Google provides a great set of high-fidelity stencils, icons, colors, and fonts that can be used for making design comps. The stencils include realistic mock-ups of common Android user interface controls. When you are ready to create your design comps, you may opt to roll your own, although using these downloads will make your job a whole lot easier and save you a great amount of time. Many different formats are available for download, so you can choose your graphics editor of choice. You can download these files here: http://d.android.com/design/downloads/index.html.

# Reacting Properly with Visual Feedback

Provide visual feedback that follows your style guidelines to let users know that something is about to happen or has already happened when they interact with the user interface, especially when the interaction involves imitating application operations or behaviors.

Some ways to provide visual feedback include

+   - Using color states, animations, and transitions.
+   - Displaying alert messages or dialogs to confirm or acknowledge before making a final decision. An alternative to confirming or acknowledging is the Undo pattern, similar to what is found in the Gmail application. When a user deletes an email, rather than asking for confirmation or acknowledgment, a Toast message with an Undo option is made available in case the message was unintentionally deleted.
+   - Using Toast messages to provide feedback that does not require important decisions to be confirmed or acknowledged.
+   - Using the Android Design Support library to maintain backward-compatible material designs for supporting Android devices, version 2.1 or newer. The following