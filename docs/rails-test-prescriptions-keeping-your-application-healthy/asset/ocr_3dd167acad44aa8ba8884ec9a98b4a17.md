Now we need to get the process_flit() method under test. The test might look like this:

```
test "a flit is processed correctly if it has followers" do
  user = User.create(:screen_name => "zot")
  follower = user.followers.create(:screen_name => "jennyw")
  flit = Flit.new(user, "Hello to $jennyw, How are things on earth?")
  flit.process_flit
  assert_equal(1, follower.timeline.size)
end
```

For this test to work, we need to prevent the flit_server object in the original code from actually calling the production server that will not exist in the test environment. For the sake of argument, we'll assume there's a compelling reason a normal mock package can't be used here—possibly because the flit_server object is too tightly intertwined with the rest of the code. We have two problems to solve. We need to create a flit_server object that will perform test-safe activities when called, and we need to inject that object into Ruby so it is the object used when the method is run under test.

Luckily for us, Ruby is extremely flexible when it comes to redirecting code execution.6 In a complex object-oriented language, we might have to create a new subclass of the expected object and override the methods in question. We can do that in Ruby, too:

```
class TestFlitServer < FlitServer
  def check_for_mentions(flit)
    # test code
  end

  def follower_list(user)
    # test code
  end
end
```

Depending on the details of the FlitServer class, there may be other methods that we must override, such as the constructor.

There are a couple of other Ruby ways to do something similar. Rather than create a subclass, we can create an instance for testing and add overriding methods to that instance's singleton class.

6. Of course, this is exactly the kind of flexibility that drives security-minded programmers from other languages crazy. But here we're using it for good, not evil.