```
virtual ~Colleague() = default;
void sendEvent(const std::string& event) {
    if (mediator_) {
        mediator_->notify(this, event);
    }
}
virtual void receiveEvent(const std::string& event) = 0;
};
```

```
class ConcreteColleagueA : public Colleague {
public:
    using Colleague::Colleague;
    void receiveEvent(const std::string& event) override {
        std::cout << "ConcreteColleagueA received event: " << event << std::en
    }
};
```

```
class ConcreteColleagueB : public Colleague {
public:
    using Colleague::Colleague;
    void receiveEvent(const std::string& event) override {
        std::cout << "ConcreteColleagueB received event: " << event << std::en
    }
};
```

```
class ConcreteMediator : public Mediator {
    std::vector<Colleague*> colleagues;
public:
    void addColleague(Colleague* colleague) {
        colleagues.push_back(colleague);
    }
    void notify(Colleague* sender, const std::string& event) override {
        // Scoped complex logic based on sender and event type.
        for (auto* colleague : colleagues) {
            if (colleague != sender) {
                colleague->receiveEvent(event);
            }
        }
    }
};
```