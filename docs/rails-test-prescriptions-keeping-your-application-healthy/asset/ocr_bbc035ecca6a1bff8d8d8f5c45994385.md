This code calls a number of things that are probably attributes that could be set with data, such as amount_paid or item.quantity, but it also calls a few things that could be complex methods in their own right, such as credit_card_is_valid?() or item.ready_to_ship().

A possible test for this code would mock those methods and might look like this (assume we're using factory_girl and have blueprints set):

```
test "calculating order status" do
  order = Factory(:order, :amount_paid >> 2.50)
  order.expects(:credit_card_is_valid?).at_least_once.returns(true)
  item1 = Factory(:line_item, :quantity >> 1, :cost >> 3.50)
  item1.expects(:ready_to_ship?).returns(true)
  item2 = Factory(:line_item, :quantity >> 2, :cost >> 5)
  item2.expects(:ready_to_ship?).returns(false)
  order << item1
  order << item2
  order.calculate_order_status
  assert_equal 3.50, order.total
  assert !order.paid_in_full
end
```

Lines 2 and 3 set up the order and a mock for the credit_card_is_valid?() method. Lines 4–9 set up the items, with the actual test action taking place in line 10 and the last lines performing the validation. In a full test suite, we'd test a couple of other combinations of values, so some of the mock setup would probably be extracted to a repeatable method— either an explicit setup block or a method that is called by each test.

The strength of this process is that it allows us to unit test without further tangling the existing code logic: it's possible that credit_card_is_valid?() depends on another three different attributes of the order, the user, or the payment system, and that's a mess that we don't want to get into at this particular moment. The mock test lets us isolate logic issues. An additional strength of this style of mock object testing is that it limits test coverage to the method under test, making the coverage report more accurate.

However, there are some problems to watch out for. It can become time-consuming to set up the external mocks for a complex method, and we run the same risk as with any mock object testing, namely, that our test becomes a tautology because it's just parroting the input to the mock objects. We have to keep the mock data to the external methods and classes in order to avoid that problem.