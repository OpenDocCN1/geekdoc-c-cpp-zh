In most cases, the parameters argument is the only one passed to the controller and so is written as a list of key/value pairs rolled into a hash by Ruby. However, there are optional third and fourth arguments to these test methods that set hashes for the session and flash, respectively. In the following snippet, the session is getting a user ID and current project, and the flash is getting a notice:

```
get :show, {:id => @task.id.to_s}, {:user_id => "3",
:current_project => @project.id.to_s}, :notice => "Flash text"
```

The xhr() method simulates an Ajax call to the controller. The signature of the method is a little different; the first argument is the HTTP verb, the second is the controller method, and the remaining arguments match the order of the other HTTP mimic methods:

```
test "my ajax call" do
  xhr :post, :create, :task => {:id => "3"}
end
```

The controller will respond to a test call made with the xhr() exactly the way it would respond to an actual Ajax request. That is to say, if you use the more modern respond_to blocks, then the request will match the format.js block. Alternatively, the controller method xhr? will return true for the action being tested.

There are two gotchas in simulating controller calls. The first is that the controller method is called directly without working through the routes file. This means the test is not verifying whether the method in question is actually reachable using the given HTTP verb—that can be done via a separate routing test that we’ll cover later in Section 8.6, Testing Routes, on page 137. This can be particularly annoying for RESTful controllers, where the HTTP verb is salient, and the test can mask a potential issue by using an unexpected HTTP verb without catching the problem.

I get snared by this trap when testing the intersection of Ajax and REST. If the method called via Ajax in the previous example actually doesn’t expect an HTTP POST (for example, it’s a standard RESTful edit method), the test passes, but the code fails in the browser.

Another distinction between the test environment and the real request is that real request parameters are always strings, whereas these test invocations do not convert the key/value values to strings before calling the controller method. Under many circumstances this isn’t a big deal—if you are just doing, say, a find() on an ID parameter, ActiveRecord does