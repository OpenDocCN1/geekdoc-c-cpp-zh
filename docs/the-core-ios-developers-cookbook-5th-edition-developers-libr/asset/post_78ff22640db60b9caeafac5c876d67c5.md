
- Aggregate information. When working with complex views that function as a single unit, build all the information in that view into a single descriptive label and attach it to that parent view. For example, in a table view cell with several subviews but without individual controls, you might aggregate all the text information into a single label that describes the entire cell.

- Label only at the lowest interaction level. When users need to interact with subviews, label at that level. Parent views, whose children are accessible, do not need labels.

- Localize. Localizing your accessibility strings opens them up to the widest audience of users.

## Hints

Assign the accessibilityHint property to set an element’s hint. Hints tell users what to expect from interaction. In particular, they describe any nonobvious results. For example, consider an interface where tapping on a name—for example, John Smith—attempts to call that person by telephone. The name itself offers no information about the interaction outcome, so offer a hint telling the user about it—for example, “Places a phone call to this person,” or even better, “Places a phone call to John Smith.” Here are tips for building better hints:

- Use sentence form. Start with a capital letter and end with a period. Do this even though each hint has a missing, implied subject. For example, in “Clears text in the form,” the implied subject is “This button.” Using sentence format ensures that VoiceOver speaks the hint with proper inflection.

- Use verbs that describe what the element does, not what the user does. “[This text label] Places a phone call to this person,” provides the right context for the user. “[You will] Place a phone call to this person.” does not.

- Do not say the name or type of the GUI element. Avoid hints that refer to the UI item being manipulated. Skip the GUI name (its label, such as “Delete”) and type (its class, such as “button”). VoiceOver adds that information where needed, preventing any overly redundant playback, such as the confusing “Delete button [label] button [VoiceOver description] button [hint] removes item from screen.” Use the succinct “Removes item from screen.” instead.

- Avoid the action. Do not describe the action that the user takes. Do not say “Swiping places a phone call to this person” or “Tapping places a phone call to this person.” VoiceOver uses its own set of gestures to activate GUI elements. Never refer to gestures directly.

- Be verbose. “Places call” does not describe the outcome as well as “Places a call to this person,” or, even better, “Places a call to John Smith.” A short but thorough explanation better helps the user than one that is so terse the user has to guess about details. Avoid hints that require the user to listen again before proceeding.

- Localize. As with labels, localizing your accessibility hints works with the widest user base.

## Testing with the Simulator

The iOS simulator's Accessibility Inspector is designed for testing accessible applications before deploying them to the iOS device. The simulator's inspector simulates VoiceOver interaction with your application, providing immediate visual feedback via a floating pane (there is no actual voice produced) without requiring the use of the VoiceOver gesture interface directly. Because you cannot replicate many VoiceOver gestures with the simulator (such as triple-swipes and sequential hold-then-tap gestures), the inspector focuses on describing interface items rather than responding to VoiceOver gestures.

Enable this feature by opening Settings > General > Accessibility. Switch the Accessibility Inspector to On. The inspector, shown in Figure 15-2, immediately appears. It lists the current settings for the currently selected accessible element.

> **Note** Unfortunately, Apple's current Xcode 5 development tools do not properly support the simulator's Accessibility Inspector. Apple should remedy this in a future update. The screen shots presented here are edited compositions based on the current presentation in Xcode 5 along with the valid inspector content provided with Xcode 4.6. The fully functional screens should be similar to those provided.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_624_0.png)

Figure 15-2 The iPad simulator's Accessibility Inspector highlights the currently selected GUI feature, revealing its label, hint, and other accessibility properties.

Know how to enable and disable the inspector: The circled X in the top-left corner of the inspector controls that behavior. Click it once to shrink the inspector to a disabled single line. Click again to restore the inspector to active mode. For the most part, keep the inspector disabled until you actually need to inspect a GUI item. Figure 15-3 shows a button interface as described in the Accessibility inspector.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_625_0.png)

Figure 15-3 The Accessibility Inspector reflects the values set either in IB or in code that describe the currently selected item.

Like VoiceOver, the inspector interferes with normal application gestures. It will slow down your work, so use it sparingly (normally when you are ready to test). Launch your application with the inspector disabled but available. Navigate to the screen you want to work with and then enable the inspector.

When you update accessibility hints in code, the inspector updates in real time to match those changes. Activating the inspector allows you to view the current hint as those changes happen, ensuring that the onscreen hints and labels reflect the up-to-date interface.

## Broadcasting Updates

Your application should post notifications to let the VoiceOver accessibility system know about onscreen element changes outside direct user interaction:

- When you add or remove a GUI element the UIAccessibilityLayoutChangedNotification gives the VoiceOver accessibility system a heads-up about those changes.
- Applications can post a UIAccessibilityPageScrolledNotification after completing a scroll action. The notification’s object should contain a description of the new scroll position (for example, “Page 5 of 17” or “Tab 2 of 4”).
- When the zoomed frame changes, send a UIAccessibilityZoomFocusChanged notification. Include a user dictionary with type, frame, and view parameters. These parameters specify the type of zoom that has taken place, the currently zoomed frame (in screen coordinates), and the view that contains the zoomed frame.

In addition to these change updates, you can broadcast general announcements through the accessibility VoiceOver system. UIAccessibilityAnnouncementNotification takes one parameter, a string, which contains an announcement. Use this to notify users when tiny GUI changes take place, or for changes that only briefly appear on screen, or for changes that don’t affect the UI directly.

## Testing Accessibility on iOS

Testing on the iPhone or iPad is a critical part of accessibility development. The device enables you to work with the actual VoiceOver utility rather than a window-based inspector. You hear what your users will hear and can test your GUI with your fingers and ears rather than with your eyes.

Like the simulator, the iPhone provides a way to enable and disable VoiceOver on-the-fly. Although you can enable VoiceOver in Settings and then test your application with VoiceOver running, you’ll find that it’s much easier to use a special toggle. The toggle lets you avoid the hassle of navigating out of Settings and over to your application by using VoiceOver gestures. You can switch VoiceOver off, use normal iOS interactions to get your application started, and then switch VoiceOver back on when you’re ready to test.

To enable that toggle, follow these steps:

1. Go to the Accessibility settings pane: Navigate to Settings > General > Accessibility.
2. Locate and tap Accessibility Shortcut to display a list of possible accessibility actions for when you triple-click the hardware Home button.
3. Choose VoiceOver to set it as your triple-click action. When it is selected (a check appears to its right), enable and disable VoiceOver by triple-clicking the physical Home button at the bottom of your iOS device. A spoken prompt confirms the current VoiceOver setting.
