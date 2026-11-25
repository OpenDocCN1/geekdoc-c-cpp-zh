The test fails. As referenced in a previous footnote, in line 4 we’re comparing literal string objects rather than the dates.

To pass the test, we add a `before_save()` callback to the `StatusReport` class:

```
```ruby
class StatusReport < ActiveRecord::Base
  belongs_to :project
  belongs_to :user

  before_save :set_status_date

  def set_status_date
    self.status_date = Date.today
  end
end
```
```

Now the test passes. But there’s one more thing to worry about—if the `status_date` has already been set before the report is saved, the original date should be used. As the code stands now, the `status_date` will change whenever the model is edited. In the TDD process, we force ourselves to make that code change by exposing the error with a test. Here’s how, in `test/unit/status_report_test.rb`:

```
```ruby
  test "saving a status report that has a date doesn't override" do
1   actual = StatusReport.new(:status_date => 10.days.ago.to_date)
2   actual.save
3   actual.reload
4   assert_equal(10.days.ago.to_date.to_s, actual.status_date.to_s)
5 end
```
```

The `to_date()` methods in lines 2 and 5 are there to convert between `10.days.ago`, which is a Ruby `DateTime` object, and the `status_date`, which is a Ruby `Date` object. Without that conversion, we will get an error because the string formats won’t match in line 5.

The `reload()` call in line 4 forces `ActiveRecord` to re-retrieve the record from the database. `ActiveRecord` does not prevent a database record from having multiple live objects pointing to it. In this particular case, the controller creates a new instance from the database and saves that instance, without touching the actual variable created for the test. As a result, the database version has typecast the `status_date` to a `Date` when saving, but the live version in memory hasn’t gotten that change.

In general, it’s a good idea to reload any object being tested and saved. This is most commonly an issue in controller tests, where you might create an object during setup and then another object is created during the controller action that is backed by the same database record. In