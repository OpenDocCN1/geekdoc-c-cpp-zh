Using Auto Layout and standard UIKit text elements, much of the work will be handled for you. Generally, resetting the font on the UILabel or UITextView will invalidate the intrinsic content size and force a re-layout. For manual, frame-based layout, you need to call setNeedsLayout to trigger a re-layout.

# Summary

When an iOS application opens itself to Accessibility, it becomes an active participant in a wider ecosystem, with a larger potential user base. Here are a few thoughts to take with you:

+   - Including accessibility labels and hints creates new audiences for your application, just as language localizations do. Adding these takes relatively little work to achieve and offers excellent payoffs to your users.
+   - Keep the role of labels and hints in mind as you prepare an auditory description of your application in IB.
+   - Don't be afraid to change hints programmatically. Let your interface descriptions update as your interface does, to provide the best possible experience for visually impaired users.
+   - iOS’s accessibility system is an evolving system. Keep on top of Apple’s documentation to find the latest updates and changes.
+   - Test with Screen Curtain. A blank screen provides the best approximation of the VoiceOver user experience.