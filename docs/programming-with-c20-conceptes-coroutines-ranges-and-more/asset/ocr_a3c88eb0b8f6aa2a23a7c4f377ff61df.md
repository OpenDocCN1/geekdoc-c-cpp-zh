all our types with this name, but I like to overstate it here a little. More important than the name of the type is the deleted default constructor in 3. Below are two attempts to create an object of type NotDefaultConstructible on the stack without initializing x explicitly. Look at it and answer the question, what do you think C does?

```
// NotDefaultConstructible ndc1;  This statement does not compile
                                    as intended

    What do you think does this statement does?
NotDefaultConstructible ndc2{};
```

So hands up, who thinks that ndc2 does rightfully not compile? We did all we could to make it fail at compile-time, so what can possibly go wrong? Well, according to C++17 rules for aggregates, the braced initialization finds a way to default initialize ndc2. But wait, you say, there is always the C++98 trick making the special member private. The code below now does for sure not compile, right?

```
struct NotDefaultConstructible {
    int x;

private:
    // Prevent default construction
    NotDefaultConstructible() = delete;
};

// NotDefaultConstructible ndc1;  This statement does not compile
                                    as intended

    What do you think does this statement does?
NotDefaultConstructible ndc2{};
```

Well, do you really think that it doesn't compile, or is that more a wish? It is the latter. Even with a deleted private constructor, 6 does initialize ndc2. Why, you ask? Because braced initialization for aggregates can bypass the deleted constructor in C++17. I spare you the entire rules. Just take my word. This is the case. That the name of the types does not matter to the compiler is granted, but that our attempt