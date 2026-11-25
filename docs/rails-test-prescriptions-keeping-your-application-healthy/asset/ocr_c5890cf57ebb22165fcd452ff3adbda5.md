# ## 8.4 Testing Controller Response

The most basic thing you usually want to verify in a controller method is that it returns the HTTP status code you expect and that the appropriate Rails template is placed in charge of returning the response. Rails provides three assertion methods to help: assert_redirected_to(), assert_response(), and assert_template().

When you’re expecting a normal HTTP response and not a redirection, you can indicate your expectation in the test with a combination of assert_response() and assert_template(), like so:

```
```ruby
test "successful index request" do
  get :index
  assert_response :success
  assert_template "index"
end
```
```

Let’s break that down. assert_response() actually verifies the response code sent by Rails to the browser. Typically, the expected value from the test is :success, meaning code 200, or :redirect, which matches any of the 300–399 range that indicates a redirect of some form or other. Other special values are :missing to match a 404 error, and :error, which matches any of the 500–599 error range. Instead of a special value, the expected argument can also be the exact integer of the expected response. All the individual response codes also have their own specific, if rarely used, symbolic equivalent.³

The assert_template() verifies which template Rails uses to generate the response. The template name is specified exactly as it would be in the controller using render :action—the template name can be a string or a symbol. If the argument is just a single string or symbol, then it is checked against the name of the main template that rendered the action. If you call assert_template() with a key value argument of the form assert_template :partial => '_user_data_row', then you are testing whether the specified partial is called when the controller action is rendered. The partial name in the test method must include the leading underscore. Adding the :count option verifies that the specified partial was called a specific number of times, which is potentially useful for a partial that is rendered inside a loop.

3. There are about 50 different status codes; the entire list can be found in the Rails source in actionpack/lib/action_controller/status_codes.rb.