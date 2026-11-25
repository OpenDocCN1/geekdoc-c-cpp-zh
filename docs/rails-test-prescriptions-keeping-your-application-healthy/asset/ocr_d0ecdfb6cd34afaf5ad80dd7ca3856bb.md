+   - `check(field_locator)`
+   
+     Asserts that the field matching field_locator is a checkbox and changes the checkbox to its checked state.

+   - `choose(field_locator)`
+   
+     Similar to check() but for radio buttons. Any other radio buttons in the same group would then be unchosen.

+   - `click_button(value = nil)`
+   
+     Clicks a submit button; if the value is passed, then uses that as a field locator to find the button. In Webrat, if there is no value, then it will click the first button on the page. In Capybara, the locator value is required.

+   - `click_link(text_or_title_or_id, options = {})`
+   
+     Clicks an anchor link as specified by the first argument. The text_or_title_or_id argument is similar to a field locator, except it matches against the text of the anchor tag, as well as the DOM ID or HTML title attribute. One quirk is that for text or title, Webrat does a substring text match, but DOM IDs must match exactly. Webrat intelligently handles `&nbsp;` in the text by treating it as a space and is also smart enough to follow the Rails JavaScript that fakes HTTP verbs (but not smart enough to follow Rails link_to :remote() calls). We'll talk more about Capybara and JavaScript in a moment.
+   
+     In Webrat, you can override the HTTP verb by passing a :method option, and you can disable the Rails HTTP checking by passing :javascript => false. The similar click_link_within() takes as arguments a CSS-style selector and the text or title, clicking a link only if there is a matching link within a DOM element matching the selector.
+   
+     Capybara has a different way to limit scope and takes no optional arguments. Capybara also does not perform any special treatment of `&nbsp;` arguments.

+   - `fill_in(field_locator, options = {})`
+   
+     This method has one option, and it's used in every call, as in `fill_in('Email', :with => 'rails@...')`. It looks for an input field or text area that matches the field locator and sets that field's value to the :with option when the form is eventually submitted.