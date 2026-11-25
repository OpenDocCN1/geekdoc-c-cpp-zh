# Using Mock Objects to Remove Dependencies

If you don't want to start off at 20,000-feet with acceptance tests, mock object testing is another way to get tests started without disrupting the untested context.

In a legacy context, the advantage to using mock objects is their ability to isolate a single class and method from the rest of the application by creating a mock or stub for any other method called from the method being tested. When working with a legacy application, this allows us to temporarily put aside the issue of how shaky the rest of the application may be and focus on the single part we are trying to figure out at that very moment. Similarly, factory objects make it easy to specify data as needed to easily isolate a legacy method.

In practice, this is very similar to the mock-heavy test practice associated with RSpec—only the code already exists, so it’s not test-first or behavior-first. Here’s what we do for a legacy method we need to put under test. First, we take the following legacy method (which we can assume is part of some kind of nebulous order model):

```
def calculate_order_status
self.total = 0
line_items.each do |item|
if item.quantity.blank?
LineItem.delete(item.id)
next
end
if item.cost.nil? then item.cost = 0 end
if credit_card_is_valid? && item.ready_to_ship?
self.total += item.cost * item.quantity
end
end
self.to_be_paid = self.total - self.amount_paid
if self.to_be_paid == 0
self.paid_in_full = true
end
end
```

This code is a bit of a mess. It’s doing things that should be part of the LineItem class, and it probably could stand to be split. Of course, this example barely scratches the surface of how tangled a poorly written legacy system might be.⁴

4. You really want to beware the ones with 300+ line controller methods.