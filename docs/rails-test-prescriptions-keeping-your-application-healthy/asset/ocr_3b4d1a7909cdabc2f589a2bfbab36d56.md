In a real system, you might want to refactor this long test into some shorter methods that encapsulate a call and some of the assertions that go with it. Integration tests seem to encourage the creation of reasonably elaborate mechanisms for quickly defining complicated user behavior—which when taken to their logical conclusion result in Webrat or Capybara (see Chapter 14, *Write Better Integration Tests with Webrat and Capybara*, on page 224). Here is a sample method, which takes in a user and an expected list of users already in the session. The method simulates the Ajax toggle call and confirms that the session matches the expected list:

```
```ruby
def toggle_user(user_symbol, initial_user_expectation)
  new_friend = users(user_symbol)
  xhr :post, "users/toggle_interest", :id => new_friend.id
  expected_users = initial_user_expectation.map { |sym| users(sym).id }
  assert_equal expected_users.sort, session[:interest].sort
end
```
```

The method would be called like this (note that the arguments are all symbol names from the fixture list that are converted to user instances in the method):

```
```ruby
toggle_user(:aaron, [:aaron])
toggle_user(:old_password_holder, [:aaron, :old_password_holder])
```
```

Using this kind of common factoring makes a dramatic difference in how quickly you can write integration tests.

# ## 13.4 Simulating a Multiuser Interaction

Integration testing has one more trick up its sleeve. Each integration test gets an implicit session that backs all the controller calls. That's nice, but what if you want to test the integration of two or more consecutive or simultaneous sessions? This is a common issue in, say, a social-networking site where users might be communicating with each other.

Happily, it's possible to create an arbitrary number of different sessions and validate values against any of them. By calling the method `open_session()`, you get a separate session with its own set of instance variables that you can make requests and perform assertions on. A sample might look something like this:

```
```ruby
test "user interaction" do
  aaron_session = open_session
  quentin_session = open_session
```
```