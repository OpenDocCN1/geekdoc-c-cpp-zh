The Log() function is declared as a static function in Demo2f so we can conveniently access it from anywhere in our code:

```
void Demo2f::Log(const std::string& message) {
    if (messages.size() > 10)
        messages.pop_front(); // Remove the oldest message
    messages.push_back(message); // Add the new message
}
```

The preceding code snippet ensures there is always only a maximum of the 10 latest messages in log data.

During a DrawGUI() call in the Demo2f class, we only keep and show the last 10 messages on the screen:

```
for (const auto& msg : messages) {
    DrawText(msg.c_str(), 150, 150 + 40 * line, 25, WHITE);
    ++line;
}
```

With these foundational techniques in place, you are now ready to explore algorithms commonly used in game development, which we'll explore in the next chapter.

# Summary

In this chapter, we introduced four basic types of data structures—array, list, stack, and queue. With just these data structures, we can create a simple but playable game. We can always start with simple and straightforward solutions. Use basic data structures where possible. Even the basic data structures can handle many needs in game development.

Chapter 1 introduced the basic concepts of how the Knight works. In this chapter, we took a step further by utilizing the power of the Knight to create a playable game sample. In this simple game project, we've introduced how to use Entity and derived classes to encapsulate both gameplay logic and rendering the player and enemy. In the PlayerEntity class, we demonstrate how to handle user input, while in the EnemyEntity class, we need to handle combat logic and use elapsedTime in the Update() function for time-related features such as calculating attack cool-down.

We also leverage the UIs provided by raylib to show health and timer bars, as well as a victory/defeat window. We also demonstrate how to use lists to handle console messages. The final example explained how minimal gameplay is achieved with multiple Entity classes.

In the next chapter, we will delve deeper into the algorithms that work with these data structures.