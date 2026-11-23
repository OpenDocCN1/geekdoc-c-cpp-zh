
### TRY THIS

Select the Food Dialogue Matcher Playground button. You can say any of the three commands described in this section after you click the Edit and Compare button. You can use the Matching Preferences menu option to experiment with using ordered and unordered matching.

## USING A GRAMMAR

Word spotting is not the only matching algorithm. One alternative you might consider is to use a grammar instead. Grammars are useful for scenarios beyond the ones this chapter describes. This section briefly describes how you might use a grammar and provides links for additional information.

One type of grammar you might use is JSGF (Java Speech Grammar Format) (http://java.sun.com/products/java-media/speech/forDevelopers/JSGF/). A project like Sphinx (http://cmusphinx.sourceforge.net/2011/05/building-pocketsphinx-on-android/) contains code to work with JSGF grammars.

Using a JSGF grammar, you could define an add command with the following rule:

`<addcommand> = <add> <apple | pear | grape>`

The preceding grammar specifies a rule named "addcommand" that matches the word "add" followed by "apple", "pear", or "grape". Using a grammar with the rule allows an app to match when the user wanted to add one of the three specified foods.

The JSGF grammar is very flexible. You can expand it further using wildcard operators to allow it to handle words inserted between expected command words. You can create a set of composable, reusable rules. You can weight certain words as being more important than others. You can tag certain rules to help code identify results.

The advantage of using a grammar is that it can handle complex speech patterns. If you are trying to implement a multi-part command that has many parts and many variants, or want to have many voice commands available from one prompt, a grammar may be a better approach than word spotting. For simple commands, like the ones this chapter has discussed, restricting the user to follow the grammar's specifications and the processing overhead of using a grammar may not be worth it.

## SUMMARY

After executing speech recognition, Android returns a list of strings representing what the user might have said. This chapter described various ways to determine if those strings match desired command words. To implement this matching, your app may need to use in-memory matching, query persistent storage, match multiple command parts, or determine in what order the parts appeared.

To handle in-memory matching, this chapter described using an in-memory class that used a `Set` to represent static keywords. To handle querying persistent storage, this chapter described how to use Android's built-in FTS search or Lucene. To handle ordered and unordered, multi-part commands, this chapter showed you some possible implementation approaches. To capture free text and to handle multi-part commands with increased accuracy, this chapter showed you how to match command words according to the order in which the words appeared in a user's utterance. Also, this chapter described how to make it easier to match by using two indexing strategies: stemming and phonetic indexing.

The techniques in this chapter described how to match recognition results to create voice commands. These voice commands represent single functions a user can activate. The next chapter describes techniques to combine these commands together to create voice actions that can have multiple functions and span multiple turns. In addition, it describes the software components you need to execute voice actions in a user-friendly, modular way.

## Executing Voice Actions

### WHAT'S IN THIS CHAPTER?

- Software components for defining and executing voice actions
- AlertDialog for voice actions
- Multi-turn voice actions
- A best guess to minimize recognition failure
- Diagnosing recognition failure

Chapter 17 described matching in detail. Android's speech recognizer rarely returns a single result. Instead it returns a list of possible strings that represent what the user might have said. Matching involves comparing those strings with the desired command words your voice user interface (VUI) expects.

If your VUI is simple enough, you can implement matching in the way that Chapter 17 does directly within the receiveWhatWasHeard() method. However, to include features that improve usability and to organize multi-turn voice actions, you can benefit from some additional code that this chapter describes.

The code in this chapter helps organize your VUI into VoiceAction objects and execute them. The code also provides some methods for improving the usability of your VUI by showing how your app can make a best guess and respond when recognition fails. To illustrate these concepts, the code in this chapter creates an improved version of the food dialogue example that Chapter 17 introduced.

## FOOD DIALOGUE VUI DESIGN

The food VUI design, implemented in Chapter 17, had several flaws:

- It did not use any indexing, so the app failed to understand commands failed more often than necessary.
- It didn’t have any multi-turn voice actions, so users could never add calories for any new food, nor could they cancel a remove operation.
- The app never spoke any replies after any command, so, for example, users would have no way of knowing if they successfully added or removed a food.
- If recognition failed the code simply reported “I don’t understand” instead of attempting to diagnose why or make a best guess.

To address these shortcomings, the refined food VUI design consists of two voice actions: Food Lookup and Food Edit. Users activate either by a button press. Table 18-1 describes the turns for the commands within the voice actions.

### TABLE 18-1: VUI Design for Multi-turn Food Dialogue

| VOICE ACTION | COMMAND | TURNS |
| :--- | :--- | :--- |
| Food Lookup | FoodLookup | Turn 1: User says “<foodname>.” App replies “<foodname> has X calories.” |
| Food Edit | AddFood | Turn 1: User says “add <new food name>.”<br>Turn 2: App says “How many calories for <new food name>?”<br>User says a number or “cancel.” App replies “Added <new food name> with <calories>” or “cancelled” if the user said “cancel.” |
| Food Edit | RemoveFood | Turn 1: User says “remove <foodname>.”<br>Turn 2: App says “Are you sure you want to remove <foodname>?”<br>User says “Yes” or “No” or “Cancel.” App replies “removed <foodname>” or “cancelled” if the user said “cancel.” |

In addition, the VUI adds several features needed for a more user-friendly conversation:

- Uses implicit prompting: To make users aware of the result of their voice action, the design uses implicit prompting in the remove and add commands to report what food was removed or added.
- Provides feedback if recognition fails: If the app can’t match what the user said with any expected inputs, it makes a best guess. If it cannot guess, it tries to diagnose why recognition failed and provides feedback to the user.
- Allows for cancel: At any speech prompt, it allows the user to say “cancel” to end the dialog.

The remaining sections in this chapter show you how to implement this VUI design.

### TRY THIS

Use the Multi-turn Food Dialogue button to explore how the VUI works.

## DEFINING AND EXECUTING VOICE ACTIONS

In a GUI, apps have various APIs to help them create Dialogs with buttons, show them, and respond when the user clicks. With VUIs, none of that exists. Additionally, Dialogs run on the UI thread, which keeps them from interfering with each other. Similarly, VUIs must make sure that voice actions do not interfere with each other’s audio input and output. The app must make sure not to be listening and speaking at the same time, or else it may talk to itself. This section describes the missing code you need to define and execute voice action.

Executing a voice action refers to the five-step process shown in Figure 18-1.

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_478_0.png)

FIGURE 18-1: Flow through the various steps in executing a voice action.

The five steps involved in executing a voice action are:

- 1. Activate: User starts the voice action. A simple way the user can do this is by pressing a button, but Chapter 19 describes other options.
- 2. Speak Prompt: Optionally speak something.
- 3. Listen: Start speech recognition.
- 4. Speak Response: Optionally say something in response.
- 5. Action: Do something, then possibly begin another speak prompt or listening step.

Executing voice actions requires several classes. Figure 18-2 shows how they relate. A VoiceActionExecutor controls speaking prompts, listening, and activating one active VoiceAction at a time. A VoiceAction uses one or more VoiceActionCommands to interpret recognition results. If the VoiceActionCommands match the recognition results, they may take any necessary actions or speak any responses. An app activates VoiceActionExecutor in an app specific way, such as by presenting the user with a “push to talk” button.

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_478_1.png)

FIGURE 18-2: Relationship between voice action-related classes
