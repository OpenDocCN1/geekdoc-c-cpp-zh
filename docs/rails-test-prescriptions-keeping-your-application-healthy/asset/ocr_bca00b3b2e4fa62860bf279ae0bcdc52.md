method is called with the expected arguments is enough to verify the state of the controller.

This is a potentially great use case for mock objects. Mock object tests are covered in more detail in Chapter 7, _Using Mock Objects_, on page 101, but here's a sample of how they can be used in controller testing, with the Ruby mock object tool Mocha:

```
test "should show task" do
  task = Task.new
  Task.expects(:find).with(1).returns(task)
  get :show, :id => 1
  assert_response :success
  assert_equal task, assigns(:task)
end
```

The Task.expects line has two separate functions:

+   The stub function. Bypassing the real find() method so that if the object receives a call for find(), it will return task without calling the actual Task.find() method. Note that this bypasses the database entirely.

+   The mock function. Setting up an expectation that find() will be called exactly once during this test. If that method is not called, the test will fail.

The upshot of this is that you can test the controller behavior without having to worry about the finer points of the model implementation—in fact, you can test the controller before the model method is even written. There's a downside, common to any mock testing. Setting up the mocks can be time-consuming and brittle, and if the object that you return from the mock doesn't match the real method, you may be obscuring bugs in the controller or view.

One compromise is the concept of a _spy_, which the Double Ruby mock object framework allows.^6 Essentially, you can identify the model method as being of interest, then set an assertion that the method has actually been called. In Double Ruby syntax, the test might look like this:

```
test "should show task" do
  stub.proxy(Task).find('1')
  get :show, :id => 1
  assert_response :success
  assert_received(Task) { |t| t.find('1') }
  assert_equal task, assigns(:task)
end
```

6. Spies can also be added to Mocha using an extension gem called Bourne.