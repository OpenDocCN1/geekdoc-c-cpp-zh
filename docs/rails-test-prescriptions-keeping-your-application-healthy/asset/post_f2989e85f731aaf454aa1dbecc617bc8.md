
## 14.2 Using the Acceptance Testing Rodents

Webrat and Capybara are relatively simple libraries with two main purposes: first, to provide a DSL for easily specifying form output and user interaction within an integration or acceptance test, and second, to provide a similarly uncomplicated way to specify the expected output of an interaction.

The signature element of the rodent libraries is their flexibility in how form and link elements are specified in the test; this flexibility is consistent across all of the core API methods listed in a moment. In a Webrat or Capybara API method, you identify the element to be acted on with a string. That string, which is called a *field identifier* or a *locator*, can match a DOM element in one of three ways:

- The text of the associated label (or, for anchor tags, the text inside the tag)
- The DOM ID
- The form field name (or, for anchor tags, the HTML title attribute)

If the field identifier is a regular expression, Webrat will correctly find a matching field based on the regular expression in any of these attributes except the form field name. Capybara, which is much more closely tied to XPath implementation, does not take regular expressions. The XPath back end of Capybara also means that Capybara lookups are case-sensitive, whereas Webrat lookups are not.

The following HTML snippet would be accessible from Webrat or Capybara as "Phone Number", 'phone', or 'user[phone]'.

```html
<label for="phone">Phone Number</label>
<input id="phone" name="user[phone]" />
```

Another consistent element throughout these libraries is all methods that manipulate a form element via a field identifier also serve to verify the existence of the element—if the library can’t find a matching form element, the test fails.

Most of your interaction with Webrat or Capybara occurs through the following nine methods:

- `attach_file(field_locator, path, content_type = nil)`
  Simulates a file attachment to a multipart form. The field_locator is the field getting the file, as specified previously. The path is the path to the local file, and the content_type is an optional MIME type. The Capybara version does not take a third argument.

- `check(field_locator)`
  Asserts that the field matching field_locator is a checkbox and changes the checkbox to its checked state.

- `choose(field_locator)`
  Similar to check() but for radio buttons. Any other radio buttons in the same group would then be unchosen.

- `click_button(value = nil)`
  Clicks a submit button; if the value is passed, then uses that as a field locator to find the button. In Webrat, if there is no value, then it will click the first button on the page. In Capybara, the locator value is required.

- `click_link(text_or_title_or_id, options = {})`
  Clicks an anchor link as specified by the first argument. The text_or_title_or_id argument is similar to a field locator, except it matches against the text of the anchor tag, as well as the DOM ID or HTML title attribute. One quirk is that for text or title, Webrat does a substring text match, but DOM IDs must match exactly. Webrat intelligently handles `&nbsp;` in the text by treating it as a space and is also smart enough to follow the Rails JavaScript that fakes HTTP verbs (but not smart enough to follow Rails link_to :remote() calls). We'll talk more about Capybara and JavaScript in a moment.

  In Webrat, you can override the HTTP verb by passing a :method option, and you can disable the Rails HTTP checking by passing :javascript => false. The similar click_link_within() takes as arguments a CSS-style selector and the text or title, clicking a link only if there is a matching link within a DOM element matching the selector.

  Capybara has a different way to limit scope and takes no optional arguments. Capybara also does not perform any special treatment of `&nbsp;` arguments.

- `fill_in(field_locator, options = {})`
  This method has one option, and it's used in every call, as in `fill_in('Email', :with => 'rails@...')`. It looks for an input field or text area that matches the field locator and sets that field's value to the :with option when the form is eventually submitted.

- `save_and_open_page()`
  This is a wildly helpful method used to diagnose tests that aren't working as expected. It causes the current response to be saved to a file (including any DOM changes from other methods like fill_in) and then opened in your default browser.2 This is helpful in Cucumber tests, too.

- `select(option_text, options = {})`
  Also used with an option most of the time, select("Automotive", :from => "industry"). This method causes an HTML option with the given display text to be the selected option in its select menu. If a :from option is specified, that is used as a field locator for the select box.

- `select_date(date_to_select, options = {})`
  `select_date(time_to_select, options = {})`
  `select_time(time_to_select, options = {})`
  This trio of methods, which are only in Webrat, lets you specify an entire date/time series of pickers in one go, assuming that your form uses the Rails default date and time pickers. Most JavaScript pickers give you a text field that you can manipulate via fill_in(). The :from() option is used as in select(), and these methods all share an :id_prefix option that matches a prefix specified when the date fields are created.

- `uncheck(field_locator)`
  The converse of check().

- `visit(url = nil, http_method = :get, data = {})`
  Creates a browser request to the specified URL, using the specified HTTP verb and passing the key/value pairs in the data argument as parameters. Normally, you'd use this at the beginning of a test; later requests would be triggered by click_button() or click_link(). In Capybara, the method signature is visit(path, attributes = ()), and the HTTP verb is preset to GET.

2. The Webrat docs say the opening works only in Mac OS X, but the docs for the gem Webrat uses (Launchy) doesn't seem to make any similar claim. See http://rubyminds.com/using-webrats-save_and_open_page-on-linux for Linux instructions.

## 14.3 A Brief Example

In Section 13.3, *Simulating Multipart Interaction*, on page 218, we saw an example of an integration test that used the Rails core integration test features to test adding a friend to Huddle. Let’s take a look at what that test might look like in a more rodent-y style. Here’s the test using Webrat. There are a couple of different ways this might go:

```
test "add friends" do
  visit login_path
  fill_in :login, :with => "quentin"
  fill_in :password, :with => "monkey"
  click_button :login
  assert_equal(users(:quentin).id, session[:user_id])

  visit users_path(users(:quentin))
  click "toggle_for_aaron"
  assert_equal users(:aaron).id, session[:interest]

  visit users_path(users(:old_password_holder))
  click "Toggle"
  assert_equal [users(:aaron).id, users(:old_password_holder).id].sort,
    session[:interest].sort

  visit users_path(users(:old_password_holder))
  click "Toggle"
  assert_equal [users(:aaron).id], session[:interest]

  visit users_path(users(:rover))
  assert_select "div.interest" do
    assert_select "div", :text => "Aaron", :count => 1
    assert_select "div", :text => "Old", :count => 0
  end
end
```

There are a few things that are interesting about this test relative to the basic integration test.

This test has much more of an acceptance test style than the original test. The language has changed, moving away from application-like language such as `get 'users/show', :id => users(:quentin).id` to the somewhat more user-level language `visit users_path(users(:quentin))` and click "Toggle".[^3] Where the original integration test made server calls directly from code, this test infers server calls based on simulating form submits and user

[^3]: I can’t imagine it makes much difference, but you can assume that I mean the capitalized “Toggle” to be the text label, and the lowercase “toggle_for_aaron” to be a DOM ID.
