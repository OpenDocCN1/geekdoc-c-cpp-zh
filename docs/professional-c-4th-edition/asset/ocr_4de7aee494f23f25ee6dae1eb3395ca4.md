# Using an Observer

Following is a very simple test that demonstrates how to use the observer pattern.

```
ObservableSubject subject;
ConcreteObserver1 observer1;
subject.addObserver(observer1);
subject.modifyData();
std::cout << std::endl;
ConcreteObserver2 observer2;
subject.addObserver(observer2);
subject.modifyData();
```

The output is as follows:

```
ConcreteObserver1::notify()
ConcreteObserver1::notify()
ConcreteObserver2::notify()
```

# SUMMARY

This chapter has given you just a taste of how patterns can help you organize object-oriented concepts into high-level designs. A lot of design patterns are cataloged and discussed on Wikipedia¹. It's easy to get carried away and spend all your time trying to find the specific pattern that applies to your task. Instead, I recommend that you concentrate on a few patterns that interest you and focus your learning on how patterns are developed, not just the small differences between similar ones. After all, to paraphrase the old saying, “Teach me a design pattern, and I’ll code for a day. Teach me how to create design patterns, and I’ll code for a lifetime.”