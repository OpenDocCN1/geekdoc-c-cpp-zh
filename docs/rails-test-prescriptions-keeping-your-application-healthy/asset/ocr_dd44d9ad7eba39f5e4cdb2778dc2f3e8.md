# ## 3.5 Applying Security

Now that user login is required, the form for creating a status report should no longer have the `user_id` as an entry in the form, since the currently logged-in user is assumed to be the creator. Similarly, although we haven’t specified a mechanism for setting it, the `project_id` will always be an implicit current project and also doesn’t need to be specified in a form. That leads us to a new test...well, actually an edit of an existing test. In `test_helper.rb`, add the following helper method to set a current project in the test session:

```
Download huddle3/test/test_helper.rb

def set_current_project(symbol)
  @request.session[:project_id] = projects(symbol).id
end
```

Then change the previously written status report test to remove the project and user from the test we wrote a few pages ago:

```
Download huddle3/test/unit/nd/status_reports_controller_test.rb

test "creation of status report with data" do
  set_current_project(:one)
  assert_difference('StatusReport.count', 1) do
    post :create, :status_report => {
      :yesterday => "I did stuff",
      :today => "I'll do stuff"
    }
  end

  actual = assigns(:status_report)
  assert_equal(projects(:one).id, actual.project_id)
  assert_equal(users(:one).id, actual.user_id)
  assert_equal(Date.today.to_s(:db), actual.status_date.to_s(:db))
  assert_redirected_to status_report_path(actual)
end
```

The test helper method created in the first snippet and called in line 2 shown previously sets the current project in the test session; for the moment, we don’t care that there’s no UI way to set the current project.

Now, the first draft of this section of the book actually presented this as a separate test; as a general rule, it’s not a good idea to edit existing tests unless they are actually broken by some change to the code. In this case, though, the behavior of the original test is really dangerous and must change—we don’t want the `user_id` from the form to be acknowledged at all in order to prevent a malicious user from posting nasty things under your good name. So, we edit the existing test instead.