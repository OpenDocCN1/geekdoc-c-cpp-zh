```
2) Error:
test_saving_with_a_date_doesn't_override(StatusReportTest):
ActiveRecord::RecordNotFound: Couldn't find StatusReport without an ID
/test/unit/status_report_test.rb:17:in `test_saving_with_a_date_doesn't_override'
```

What? Well, you've probably figured it out, but adding the validation causes problems in other tests.4 Specifically, status reports that were created by other tests without either text field being set are now failing their saves because they are invalid. This is admittedly annoying, because it's not really a regression in the code: the actual code in the browser probably still works fine. It's more that the shifting definition of what makes a valid StatusReport is now tripping up older tests that used insufficiently robust data.

Fixing the failing tests is straightforward. To fix the two tests in test/unit/status_report_test.rb, add the arguments (:today => "t", :yesterday => "y") to each StatusReport.new() method call, giving the following:

```
Download huddle/test/unit/status_report_test.rb
Line 1
test "saving a status report saves the status date" do
 actual = StatusReport.new(:today => "t", :yesterday => "y")
 actual.save
 assert_equal(Date.today.to_s, actual.status_date.to_s)
 end

test "saving with a date doesn't override" do
 actual = StatusReport.new(:status_date => 10.days.ago.to_date,
 :today => "t", :yesterday => "y")
 actual.save
 actual.reload
 assert_equal(10.days.ago.to_date.to_s, actual.status_date.to_s)
 end
```

This puts enough data in the report to make the test pass—we don't need to care what the data actually is. For Rails 2.x, a similar change needs to be made in test/functional/status_reports_controller_test.rb:

```
Download huddle/test/functional/status_reports_controller_test.rb
test "should create status report" do
 assert_difference('StatusReport.count') do
 post :create, :status_report => { :today => "t", :yesterday => "y" }
 end
 assert_redirected_to status_report_path(assigns(:status_report))
 end
```

4. In Rails 2.x, you also get a test failure in StatusReportTest for the test of the create action because of a difference in the behavior of the generated test. In Rails 3, that action is passed default values based on fixture data, so the validation works. In Rails 2, the generated test passes an empty hash to the controller.