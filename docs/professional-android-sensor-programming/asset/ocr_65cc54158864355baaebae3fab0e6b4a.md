The remaining sections in this chapter show you how to implement this VUI design.

# TRY THIS

Use the Multi-turn Food Dialogue button to explore how the VUI works.

# DEFINING AND EXECUTING VOICE ACTIONS

In a GUI, apps have various APIs to help them create Dialogs with buttons, show them, and respond when the user clicks. With VUIs, none of that exists. Additionally, Dialogs run on the UI thread, which keeps them from interfering with each other. Similarly, VUIs must make sure that voice actions do not interfere with each other’s audio input and output. The app must make sure not to be listening and speaking at the same time, or else it may talk to itself. This section describes the missing code you need to define and execute voice action.

Executing a voice action refers to the five-step process shown in Figure 18-1.

![](bbox=[0.05, 0.43, 0.9, 0.5])

FIGURE 18-1: Flow through the various steps in executing a voice action.

The five steps involved in executing a voice action are:

+   1. Activate: User starts the voice action. A simple way the user can do this is by pressing a button, but Chapter 19 describes other options.
+   2. Speak Prompt: Optionally speak something.
+   3. Listen: Start speech recognition.
+   4. Speak Response: Optionally say something in response.
+   5. Action: Do something, then possibly begin another speak prompt or listening step.

Executing voice actions requires several classes. Figure 18-2 shows how they relate. A VoiceActionExecutor controls speaking prompts, listening, and activating one active VoiceAction at a time. A VoiceAction uses one or more VoiceActionCommands to interpret recognition results. If the VoiceActionCommands match the recognition results, they may take any necessary actions or speak any responses. An app activates VoiceActionExecutor in an app specific way, such as by presenting the user with a “push to talk” button.

![](bbox=[0.68, 0.7, 0.92, 0.85])

FIGURE 18-2: Relationship between voice action-related classes