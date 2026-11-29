However, there's one problem with this test, as shown here:

```
```
error[E0596]: cannot borrow immutable field `self.sent_messages` as mutable
  --> src/lib.rs:52:13

51 |        fn send(&self, message: &str) {
   |           ---- in method via here to make mutable
52 |            self.sent_messages.push(String::from(message));
   |            ^^^^^^^^^^^^^^^^^^^^ cannot mutably borrow immutable field
```
```

We can't modify the MockMessenger to keep track of the messages, because the send method takes an immutable reference to self. We also can't take the suggestion from the error text to use `&mut self` instead, because then the signature of send wouldn't match the signature in the Messenger trait definition (feel free to try it out and see what error message you get).

This is a situation in which interior mutability can help! We'll store the sent_messages within a RefCell<T>, and then the send message will be able to modify sent_messages to store the messages we've seen. Listing 15-22 shows what that looks like.

```
```
src/lib.rs
# [cfg (test)]
mod tests {
use super::*;
use std::cell::RefCell;

struct MockMessenger {
sent_messages: RefCell<Vec<String>>,
}

impl MockMessenger {
fn new() -> MockMessenger {
MockMessenger { sent_messages: RefCell::new(vec![]) }
}
}

impl Messenger for MockMessenger {
fn send(&self, message: &str) {
self.sent_messages.borrow_mut().push(String::from(message));
}
}

# [test]
fn it_sends_an_over_75_percent_warning_message() {
// --snip--
assert_eq!(mock_messenger.sent_messages.borrow().len(), 1);
}
```
```

*Listing 15-22. Using `RefCell<T>` to mutate an inner value while the outer value is considered immutable*