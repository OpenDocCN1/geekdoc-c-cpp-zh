
## 3.5 Applying Security

Now that user login is required, the form for creating a status report should no longer have the `user_id` as an entry in the form, since the currently logged-in user is assumed to be the creator. Similarly, although we haven’t specified a mechanism for setting it, the `project_id` will always be an implicit current project and also doesn’t need to be specified in a form. That leads us to a new test...well, actually an edit of an existing test. In `test_helper.rb`, add the following helper method to set a current project in the test session:

```ruby
# Download huddle3/test/test_helper.rb

def set_current_project(symbol)
  @request.session[:project_id] = projects(symbol).id
end
```

Then change the previously written status report test to remove the project and user from the test we wrote a few pages ago:

```ruby
# Download huddle3/test/unit/nd/status_reports_controller_test.rb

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

### 3.6 Punishing Miscreants

The time has come to punish evildoers who try to get around the site by putting somebody else's user_id into their form submit. Right now, based on the previous code, the submitted ID is ignored, and the actually-logged-in user is used instead. But why not kick out any user trying to fake a user_id? The test, in status_reports_controller_test.rb, looks like this:

```ruby
# Download huddle3/test/functional/status_reports_controller_test.rb

test "redirect and logout if the user tries to snipe a user id" do
  noel = User.create!({:email => "railsrecipscrip...@gmail.com",
                       :password => "banana", :password_confirmation => "banana"})
  set_current_project(:one)
  assert_no_difference("StatusReport.count") do
    post :create, :status_report => {
      :user_id => noel.id,
      :yesterday => "I did stuff",
      :today => "I'll do stuff"
    }
  end
  assert_nil session[:user_id]
  assert_redirected_to(new_user_session_path)
end
```

There are a few differences between this test and the previous one. In line 7, we've added the user_id for a newly created user to the params. In line 5, we're explicitly testing that StatusReport.count does not change—that no new report is created. Finally, lines 11 and 12 assert that the user is logged out and bounced back to the login page.

There are several things about that test that will fail at the moment (although it makes sense long term to keep it as one test). It's best to fix these things one at a time. The first failure is the assert_no_difference() call, so we need to prevent the creation of the new object.

The first attempt has two problems. First, it's ugly. Second, it doesn't work:

```ruby
def create
  if params[:status_report][:user_id].nil? ||
     (params[:status_report][:user_id] == current_user.id)
    params[:status_report].merge!(:user_id => current_user.id,
      :project_id => current_project.id)
    @status_report = StatusReport.new(params[:status_report])
  end
  respond_to do |format|
    if @status_report && @status_report.save
      flash[:notice] = 'StatusReport was successfully created.'
      format.html { redirect_to(@status_report) }
      format.xml  { render :xml => @status_report, :status => :created,
        :location => @status_report }
    else
      format.html { render :action => "new" }
      format.xml  { render :xml => @status_report.errors,
        :status => :unprocessable_entity }
    end
  end
end
```

In lines 2-6, we're attempting to create the object only if there is a user ID; and if the ID differs from the current user, the existence of the object is a prerequisite for the save test in line 9.

It doesn't work because in the failure case, the code tries to render the new action, which assumes the existence of @status_report. We could try to make that a redirect in line 16, but that's going down a rat hole that we'd only have to walk away from in just a second. Let's try a more general solution:

```ruby
def create
  if params[:status_report][:user_id] &&
     params[:status_report][:user_id] != current_user.id
    sign_out(current_user)
    redirect_to new_user_session_path
    return
  end
  params[:status_report].merge!({ :user_id => current_user.id,
    :project_id => current_project.id })
  @status_report = StatusReport.new(params[:status_report])
  respond_to do |format|
    if @status_report.save
      flash[:notice] = 'StatusReport was successfully created.'
      format.html { redirect_to(@status_report) }
      format.xml { render :xml => @status_report, :status => :created,
        :location => @status_report }
    else
      format.html { render :action => "new" }
      format.xml { render :xml => @status_report.errors,
        :status => :unprocessable_entity }
    end
  end
end
```

Now the tests all pass. The if statement on line 2 grabs invalid forms, and the logout and redirect happen there, with the return on line 6 preventing further processing.

It would be nice to make this a more general method—the problem is that if we just convert the initial if statement into a helper method, the return statement still needs to be in the actual controller action. If it’s not, the action continues to process, and we get a double-render error.

Here’s one solution: the general part of method goes in the ApplicationController. It performs the same test against the current user’s ID, does the logout and redirect if they don’t match, and returns true.

```ruby
def redirect_if_not_current_user(user_id)
  if user_id && user_id != current_user.id
    sign_out(current_user)
    redirect_to new_user_session_path
    return true
  end
  false
end
```

The controller method now needs to take that result and use it to stop its own processing.

```ruby
# Download huddle3/app/controllers/status_reports_controller.rb

def create
  redirect_if_not_current_user(params[:status_report][:user_id]) and return
  params[:status_report].merge!(:user_id => current_user.id,
                                :project_id => current_project.id)
  @status_report = StatusReport.new(params[:status_report])

  respond_to do |format|
    if @status_report.save
      format.html { redirect_to(@status_report,
                                :notice => 'Status report was successfully created.') }
      format.xml  { render :xml => @status_report, :status => :created,
                                :location => @status_report }
    else
      format.html { render :action => "new" }
      format.xml { render :xml => @status_report.errors,
                                :status => :unprocessable_entity }
    end
  end
end
```

Line 2 is the key here: it calls the general method and then returns if the result is true. That version is the most readable, even if it's a bit Perl-ish. We could also try the following:

```ruby
return if redirect_if_not_current_user(params[:status_report][:user_id])
```

Or:

```ruby
if redirect_if_not_current_user(params[:status_report][:user_id])
  return
end
```

Or, we could try using a `before_filter` at the top of the controller:

```ruby
before_filter :redirect_if_not_current_user, :only => [:create]
```

In that case, we don't need anything in the `create()` method, but the helper method needs to change in a couple of ways. First, the return value needs to flip and return `false` if the redirect happens in order to stop further processing and return `true` if the user is OK. Second, filter methods can't take arguments, so the extraction from `params[:status_report][:user_id]` needs to take place in the filter method itself.

With that refactoring, the tests pass again.

Testing for security is generally time well spent—security tests are relatively easy to write, since in many cases we're just testing for a redirection to a login page or that key data didn't display. The trick is to be
