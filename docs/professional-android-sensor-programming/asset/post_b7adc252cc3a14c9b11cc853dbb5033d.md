
## USER INTERFACE SCREEN FLOW

Android provides speech recognition and TTS, but an app needs other user interface elements to implement a complete VUI. A VUI can have one or more voice actions. Each voice action requires one or more turns to accomplish a task. A turn consists of a user action or utterance followed by a system action and/or utterance. Figure 15-3 shows the screens the user sees when completing one turn on an Android device.

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_371_0.png)

FIGURE 15-3: Sequence of screens to complete one turn of user utterance and app response.

During the turn, the user activates speech, speaks, waits, and then hears and sees the response. Not all turns have these steps. (Some have only speech output, for example).

Figure 15-3, Screen 1, Activation: The app provides a way for the user to activate speech recognition. In this case, it is a button, but other options are available that may work when the user wants to operate the device eyes-free or hands-free.

Figure 15-3, Screen 2, Prompt: After the user clicks the button, the app indicates that it is waiting for speech input by showing a say the Magic Word dialog. The user then speaks. The dialog is Android’s default speech recognition dialog that should look familiar to users. There is customizable text within the dialog, that the app can use as a prompt to remind the users what they can say. Your design should contain the words for the prompt as well as the words the user can say when presented with the dialog.

Figure 15-3, Screen 3, Processing: The speech API controls converting audio to text while the user waits. To do this, the API records audio, sends it to Google servers, and returns with a list of possible text recognitions. The app processes these possible recognitions to determine which one the user actually said.

Figure 15-3, Screen 4, Take action: The app decides what it should do in response. For the app in Figure 15-3, the app displays “Correct! You said the magic word: tree” and speaks it using TTS. Part of your design involves crafting these responses.

As you can see, the user goes through a four-step process to complete a turn. Your voice actions may have one or more of these turns. The next section describes some factors to consider when deciding.

### VOICE ACTION TYPES

Using speech recognition and TTS, developers can build various types of voice actions for VUIs within their apps. Table 15-1 lists four types. Reader actions read text aloud, Listener actions only record what the user says. Commands are single turn actions, and multi-turn Commands can last multiple turns. An app may have a mixture of these voice actions.

### TABLE 15-1: Types of Voice Actions with Different Degrees of Complexity

| ACTION TYPE | TTS | SPEECH | STATELESS | DESCRIPTION | EXAMPLE TASK TYPES AND COMMAND WORDS |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Reader | Yes | No | Yes | Reads text. | E-mail reader, GPS navigator |
| Listener | No | Yes | Yes | Transcribes everything the user says as text. | E-mail writer |
| Command | Maybe | Yes | Yes | The user issues a command to the app via speech using a single turn. If the command fails, the user must retry. The app may speak text in reply, but does not ask follow-up questions. | Recipe reader: "Next step" E-mail reader: "Read first" |
| Multi-turn Command | Yes | Yes | No | The user issues a speech command to the app and the app may reply with additional requests for information. Because the conversation between the user and the app could have multiple turns, the app must maintain state. | To-do List management "User: Add bread" "App: which list?" "User: grocery" |

The main trade off between Reader, Listener, Command, and Multi-turn Command actions is naturalness and power versus accuracy. The more words and phrases a user can use to accomplish a goal, the more natural the action is. The more that actions accomplish, the more powerful the action is. The more accurate an action is, the easier it is for the app to understand the user. When an app restricts the vocabulary and complexity of the speech input, it becomes more accurate at the cost of naturalness and power.

The four action types cover various degrees of the trade off. A Reader action is always accurate, because the user is using traditional input methods. A Listener is less accurate because speech recognition may not understand the user and transcribe the wrong text. However, a Listener is always accurate in performing the correct function of transcribing everything the user says. A Command action is less accurate, because, like a Listener action, speech recognition may not understand the spoken input. However, a Command action can also cause the app to perform the wrong task or fail outright if the user does not say the correct command words. Despite the possibility of failure, spoken words can be more natural than clicking a button, and a speech action may accomplish a lot in just a few words. A Multi-turn Command action is even less accurate because it may take multiple turns between user and app to accomplish a task. The more turns there are, the higher the chance of a recognition error and task failure. However, a Multi-turn Command action can support complex tasks that take multiple inputs to fully complete. Additionally, Multi-turn Command actions can be more efficient in some cases because they can ask follow-up questions if needed. Using a Command would require the user to try again without any memory of previous attempts.

Beyond these are open-ended dialogue systems. Such systems are designed to be completely natural, and hence can accept any customary speech input within a domain. They are powerful because they are designed to allow the user to complete complex tasks using a variety of language. For example, an airline scheduling system might start by asking, “How can I help you?” From there, users specify the various constraints and desires for their travel in any order they please. The users use the same language they would if they were speaking to a human. The system understands all user utterances and tracks the parts of the travel the user has specified. If any gaps exist, the system queries the user for additional information. The resulting conversation could take many different paths, have a variety of vocabulary, and potentially be long. The design process is hence more involved than what is described here.

> For more information on the design of open-ended dialogue systems, consult Randy Harris's book Voice Interaction Design.

You can build many useful apps with Reader, Listener, Command, and Multi-turn Command actions alone.

## VOICE USER INTERFACE (VUI) DESIGN

Developing voice interfaces that are natural and powerful requires a well thought out and tested design. This section focuses on the design techniques you need to design a VUI. After using these techniques, your design will include a set of voice actions that have been tested on real users. Your only remaining task will be to implement that design so that Android’s speech recognition is accurate.

Apps enable users to perform various tasks traditionally using a graphical user interface (GUI) that allows them to tap and view a screen. Any of these tasks could be potentially enhanced or replaced by adding a VUI. In a VUI, the user is speaking, listening, and potentially not looking at a screen.

These two interaction methods are appropriate for different tasks and should be designed using different techniques. This section explores what methods work best for VUIs and contrasts them with some methods that are better suited for GUIs. First, it examines whether or not to add voice actions in the first place.

### Deciding Appropriate Tasks for Voice Actions

You have several considerations for determining if your task is appropriate for a voice action. The decision partially depends on the properties of speech input and output.

Using speech input incurs several potentially tedious tasks for the user. It takes extra time to process through the process of activating speech recognition, speaking, and waiting for response. The speech recognition can also fail and require the user to retry. However, in certain scenarios, the benefits of speech input outweigh the burdens of using it.

Speech output is transient and easily forgotten. If a display is not available, users must remember everything that the app says. Therefore, it is possible the users will forget what the app just said a moment ago.

Given these properties, this section contains some recommendations about what tasks are suitable for voice actions. For more recommendations, see http://java.sun.com/products/java-media/speech/forDevelopers/jsapi-guide/UserInterface.html. First, you should consider a voice action if your app addresses one of these two concerns:

- There is no other way to collect input or look at output: When the user's hands or eyes are busy, the only way to safely use the app may be speech input and output. These conditions can happen when a user is performing certain activities such as driving, cooking, or fighting a war.

- The user gains a large productivity increase compared to using a GUI: Voice actions can be very powerful and let the user accomplish a lot with a single speech input. If the voice action does not provide such a benefit, the user will prefer to use the reliable and faster GUI alternative. For example, a powerful voice action might allow a user to say one utterance instead of selecting items from five different selection boxes, or to say one word to select an action instead of scrolling down a long 100-item list.

If your app has a task that satisfies one of these concerns, a VUI may be appropriate. However, your app's task may have additional requirements that make a VUI infeasible. Hence, you should consider the following:

- Use speech input only if the user can tolerate occasional errors: Any speech input could result in occasional errors. For some tasks, such as reading e-mail, errors are acceptable. If a read e-mail command fails once in a while, the user can retry without too much distress. For other tasks, such as an app for emergency rescue, errors are unacceptable. In a time-critical app for emergency rescue, delaying an action by even a second could be life threatening.

- Use speech output for small amounts of information: Keep speech output short and do not use it to convey large amounts of information. Speech output is not good at communicating large amounts of information because users easily forget it. For example, to make certain conclusions about a table of data, a user would need to analyze it. To communicate a table of data, a VUI would need to speak every single data item. By the time the app speaks the last data item, the user has likely forgotten it all, leaving the user unable to really do any analysis. In contrast, a user would have no problem thinking about the spatially organized data in a GUI all at once.
