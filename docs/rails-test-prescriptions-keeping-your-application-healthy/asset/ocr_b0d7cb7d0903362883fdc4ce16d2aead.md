The translation to RSpec in a style where a mock object is used to cover the transition between the controller and model layer might look like:

```
```
it "assigns a newly created status_report as @status_report" do
  StatusReport.stub(:new_from_params).with({'these' => 'params'}) {
    mock_status_report(save: true) }
  post :create, :status_report => {'these' => 'params'}
  assigns(:status_report).should be(mock_status_report)
end
```
```

This is a very slight gloss on the boilerplate RSpec spec for creation in a controller. The strategy here is to set up a stub on the StatusReport class such that it responds to the method new_from_params() with a particular mock object. The spec, then, says that a particular method of the model is called, and the result is assigned to a particular instance variable of the controller. Unlike the Test::Unit test, as far as RSpec is concerned, exactly what the new_with_params() method does—even whether the method exists—is the model's problem and should be dealt with in model specs.13

In a related story, if you go back to the original test in Section 3.1, The First Test-First, on page 44 test, the upshot of this particular test was not a change in the controller; the eventual result was a change in the model. That's not a coincidence—since there's no code change in the controller, when you isolate the controller from the model, there's nothing to test in the controller.

You'll sometimes hear people say that when done well RSpec testing is a lot like design—this is what they're talking about. The structure of a good RSpec test actually implies the structure of the resulting application. Specifically, RSpec's bias toward testing modules in isolation encourages you to place your test in the place where the code is actually changing, which in turn encourages you to write code where the modules interact as little as possible. From a code quality standpoint, less interaction is generally a good thing. However, because RSpec is so keen on isolating modules, it becomes very important to have an end-to-end test of some kind, such as an integration test or Cucumber test, to verify that the interface between each module works as you expect.

13. Of course, you can write mock style tests in Test::Unit. I didn't, in part because in the tutorial we are using only Rails core features.