
## Table 15-1 Common VoiceOver Gestures for Applications

| Task | VoiceOver Equivalent |
| :--- | :--- |
| Toggle VoiceOver | Triple-tap the physical Home button. |
| Toggle Screen Curtain | Three-finger triple-tap the screen (that is, tap the screen three times with three fingers). |
| Toggle VoiceOver speech | Toggle the VoiceOver speech entirely (not just for a single description) by double-tapping the screen with three fingers. |
| Stop speaking the current item | Double-tap the screen with two fingers. Repeat the gesture to resume speaking. In the home screen, when VoiceOver is not active, this gesture stops and resumes audio playback. |
| Activate an item (Example: Activate a button) | Method 1: Tap and hold the item with one finger. Tap the screen with another finger. Method 2: Tap the item to select it. Double-tap the screen to activate the button. |
| Adjust the text insertion point | With an editable text view or field selected, adjust the insertion point by flicking up or down with a single finger. The point may move by characters or by words, depending on how you have set your preferences. |
| Access the spoken text menu | With an editable text view or field selected, place two fingers on the screen and twist clockwise or counterclockwise. This gesture is properly known as the rotor. |
| Select and deselect text | Set the insertion point and enter text edit mode. Two-finger pinch open and close to select and deselect text. |
| Type text | Enter text edit mode by selecting a text field or text view and then double-tap the screen. The keyboard appears onscreen. Method 1: Tap and hold a keyboard button with your left pointer finger. Tap somewhere else on the screen with your right pointer finger. This is the best way to use the Delete key repeatedly. Method 2: Tap on a key to select it. Double-tap the screen to type that key. |
| Move sliders | Select the slider and then flick up or down with a single finger to adjust the slider value. |
| Scroll up or down one page | Flick three fingers up or down. |
| Scroll left or right one page | Flick three fingers left or right. |
| Select and speak an item | Tap the item. |
| Spell out the selected item one character or word at a time | Flick a single finger up or down. This uses the settings from the spoken text menu. |
| Move to the next or previous item | Flick a single finger left or right. |
| Read the entire screen | Two-finger flick upward. This doesn't work as consistently as it should. Alternatively, use the following approach: Flick left repeatedly to the first item in the screen. Read the screen starting from the currently selected item using the two-finger flick-down gesture. |
| Unlock | Select the Unlock slider. One-finger double-tap the screen. |

## Speech Synthesis

In iOS 7, Apple added text-to-speech capability, providing another handy tool for both accessibility and other tasks, including navigation and general fun. Use the AVSpeechSynthesizer and AVSpeechUtterance classes to speak any string you would like. This can be handy for long-form speech and provides a greater level of programmatic control than VoiceOver, including voice selection, pitch, rate, and timing. In addition, this functionality is available even when the user is not utilizing Accessibility.

Listing 15-2 demonstrates the utterance of a simple string with the added twist of randomizing the voice from all currently available English-speaking voices. You can easily change this to other languages and locales. Use AVSpeechSynthesisVoice to select a specific language or to iterate through all available voices.

### Listing 15-2 Utilizing Text-to-Speech in iOS 7

```
- (void)action
{
    // Establish a new utterance
    AVSpeechUtterance *utterance =
        [AVSpeechUtterance speechUtteranceWithString:
            @"Hello there you beautiful world!"];

    // Slow down the rate
    utterance.rate = AVSpeechUtteranceMinimumSpeechRate +
        (AVSpeechUtteranceMaximumSpeechRate -
        AVSpeechUtteranceMinimumSpeechRate) * 0.2f;

    // Set the language
    utterance.voice = [self anotherVoiceForLanguage:@"en"];

    // Speak
    AVSpeechSynthesizer *synthesizer =
        [[AVSpeechSynthesizer alloc] init];
    [synthesizer speakUtterance:utterance];
}

- (AVSpeechSynthesisVoice *)anotherVoiceForLanguage:
    NSString *lang
{
    srand(time(NULL));
    NSArray *voices = [AVSpeechSynthesisVoice speechVoices];
    NSMutableArray *voicesForLanguage =
        [[NSMutableArray alloc] init];
    for (AVSpeechSynthesisVoice *voice in voices)
    {
        if ([voice.language hasPrefix:lang])
            [voicesForLanguage addObject:voice];
    }
    NSUInteger voiceIndex =
        rand() % voicesForLanguage.count;
    return voicesForLanguage[voiceIndex];
}
```

## Dynamic Type

iOS has long supported accessibility features to adapt apps for a wide range of abilities and limitations. Now, under iOS 7, that philosophy has entered the mainstream of day-to-day app use. Users may adjust display settings throughout all their installed apps that opt in.

A single setting in General > Text Size (see Figure 15-4) globally adjusts reading size—including font weight, line height, and spacing. Younger users with strong eyes can dial back on font sizes, displaying more text out each screen. Older folks with weaker vision can push out bigger font requests with a simple drag.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_630_0.png)

Figure 15-4 Changing text size globally involves a simple slider in the General system preferences in iOS 7.

To use Dynamic Type in your app, you must select fonts via the preferredFontForTextStyle method and pass in one of the following styles: UIFontTextStyleHeadline, UIFontTextStyleSubheadline, UIFontTextStyleBody, UIFontTextStyleFootnote, UIFontTextStyleCaption1, or UIFontTextStyleCaption2. If you use the preconfigured text styles instead of specifying a font name and size directly, iOS will style and size your fonts appropriately, based on the General settings.

To respond to user changes in text size, add an observer for UIContentSizeCategoryDidChangeNotification and update your UI appropriately:

```
__weak UIViewController *weakSelf = self;
[[NSNotificationCenter defaultCenter]
    addObserverForName:UIContentSizeCategoryDidChangeNotification
              object:nil
               queue:[NSOperationQueue mainQueue]
          usingBlock:^(NSNotification *note) {
              __strong typeof(weakSelf) strongSelf = weakSelf;
              [strongSelf performSelector:@selector(updateLayout)];
          }];
```

Using Auto Layout and standard UIKit text elements, much of the work will be handled for you. Generally, resetting the font on the UILabel or UITextView will invalidate the intrinsic content size and force a re-layout. For manual, frame-based layout, you need to call setNeedsLayout to trigger a re-layout.

## Summary

When an iOS application opens itself to Accessibility, it becomes an active participant in a wider ecosystem, with a larger potential user base. Here are a few thoughts to take with you:

- Including accessibility labels and hints creates new audiences for your application, just as language localizations do. Adding these takes relatively little work to achieve and offers excellent payoffs to your users.
- Keep the role of labels and hints in mind as you prepare an auditory description of your application in IB.
- Don't be afraid to change hints programmatically. Let your interface descriptions update as your interface does, to provide the best possible experience for visually impaired users.
- iOS’s accessibility system is an evolving system. Keep on top of Apple’s documentation to find the latest updates and changes.
- Test with Screen Curtain. A blank screen provides the best approximation of the VoiceOver user experience.
