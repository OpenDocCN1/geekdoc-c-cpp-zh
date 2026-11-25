that case, the object you are holding on to in the test does not reflect changes made to the database during the controller action, leading to hours of fun as you try to figure out why your test is failing. Reloading will allow the object in your tests to see changes to the database made after the object was created.

One way to make the new test pass is this very slight change to the model:

```
```ruby
def set_status_date
  self.status_date = Date.today if status_date.nil?
end
```
```

And now the scary part: removing the status-changing line from the controller and making sure that the tests pass again. This involves removing the line of code that we just added to the controller a couple of seconds ago.

It just takes a second to remove the line, and then we can rerun rake to verify that the tests still pass.

# 3.3 More Validations

While we’re looking at the status report model, there is another one of our original three requirements we can cover, namely, the requirement that a user must enter text in at least one of the yesterday and today boxes. Back in test/unit/status_report_test.rb:

```
```ruby
test "a report with both blank is not valid" do
  actual = StatusReport.new(:today => "", :yesterday => "")
  assert !actual.valid?
end
```
```

The simplest way to pass this test is by placing the following line of code in app/models/status_report.rb:

```
```ruby
validates_presence_of :yesterday, :today
```
```

That’s great! With that line of code in place, everything will be swell. Nothing can go wrong. (Cue ominous music.) Let’s run rake:

```
```text
1) Failure:
test_saving_a_status_report_saves_the_status_date(StatusReportTest)
[/test/unit/status_report_test.rb:9]:
<"2009-08-26"> expected but was
<"">.
```
```