first argument is an HTTP verb; the second is a URL string. Remaining arguments are key/value pairs representing the options set by Rails during the routing process. If we don’t specify the controller in the option list, Shoulda will infer the controller from the name of the current test class. To chain methods that contains the expected route, and the expected and actual routes are compared using the same logic as the standard Rails routing tests described in Section 8.6, *Testing Routes*, on page 137.

# ActiveRecord Macros

There are many ActiveRecord macros, most of which are designed to be run outside of a context and check the relationships or validations of the ActiveRecord model. Again, I’ll present sample usage of the most useful in a slightly contrived test class and put any special notes at the end:

```
```ruby
class ProductTest < ActiveSupport::TestCase
  should allow_mass_assignment_of(:name)
  should allow_value("123").for(:serial_number)
  should belong_to(:company)
  should ensure_inclusion_of(:price).in_range(0 .. 100)
  should ensure_length_of(:name).is_at_most(10)

  should have_and_belong_to_many(:orders)
  should have_many(:categories)
  should have_one(:brand)
  should validate_acceptance_of(:agreement)
  should validate_numericality_of(:price)
  should validate_presence_of(:password)
  should validate_uniqueness_of(:email)
end
```
```

Some general notes: remember that all of these matchers also work with the negating should_not() method. All of the matchers that would expect an error, such as should_not allow_value, take an optional chain method with_message(), which allows us to test the exact error message. In older versions of Shoulda, many of these methods took an optional list of arguments. That functionality seems to have been removed.

The ensure_length_of() matcher has a series of chain methods to specify the length, including is_at_least(), is_at_most(), and is_equal_to.