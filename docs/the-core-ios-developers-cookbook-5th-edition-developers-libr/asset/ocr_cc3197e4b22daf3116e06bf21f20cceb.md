+   • **Be the delegate.** You set the text field’s `delegate` property to your view controller, either in code or in IB by right-clicking the text field and making the assignment there. Make sure your view controller declares and implements the `UITextFieldDelegate` protocol.

+   • **Implement the `textFieldShouldReturn:` method.** This method catches all return key presses, no matter how they are named. Use this method to resign first responder and hide the keyboard until the user touches another text field or text view.

**Note**

You can also use `textFieldShouldReturn:` to perform an action when the return key is pressed in addition to dismissing the keyboard.

Your code needs to handle each of these points to create a smooth interaction process for your `UITextField` instances.

# ## Preventing Keyboard Dismissal

Just as you can take charge of keyboard dismissal, your code can also block that action. View controllers can force keyboards to remain onscreen when the current responder does not support text. To make this happen, override the `disablesAutomaticKeyboardDismissal` method. The method returns a Boolean value that allows or disallows keyboard dismissal.

# ## Text Trait Properties

Text fields implement the `UITextInputTraits` protocol. This protocol provides eight properties that you set to define the way the field handles text input:

+   • **autocapitalizationType**—Defines the text autocapitalization style. Available styles use sentence capitalization, word capitalization, all caps, and no capitalization. Avoid capitalization when entering user names and passwords. Use word capitalization for proper names and street address entries fields.

+   • **autocorrectionType**—Specifies whether the text is subject to iOS’s autocorrect feature. When this property is enabled (set to `UITextAutocorrectionTypeYes`), iOS suggests replacement words to the user. Most developers disable autocorrection for user name and password fields, so iOS doesn’t accidentally correct myFacebookAccount to, for example, myofacial count.

+   • **spellCheckingType**—Determines whether to enable spell checking as the user types. Enable it with `UITextSpellCheckingTypeYes` and disable it with `UITextSpellCheckingTypeNo`. Spell checking is different from autocorrection, which updates items in-place as users type. Spell checking detects and underlines misspelled items in text views, providing a visual hint for corrective replacement. By default, spell checking is enabled whenever autocorrection is active.