```
FString Print = FString::Printf(TEXT("DeltaTime: %f"),
DeltaTime);
GEngine->AddOnScreenDebugMessage(1, 1.5f, FColor::Cyan,
Print, false);
}
```

Here, we create an FString called Print . Next, we use the static function Printf in FString to create an FString formatted with data using an escape sequence. We use a float , and pass in DeltaTime for its value. The result is a string containing the text "DeltaTime: " followed by the numerical value of DeltaTime converted to a string of characters. We pass this into AddOnScreenDebugMessage , using a key value of 1 and a color of Cyan . We use a value of 1.5f for the time, but this doesn't matter, because each new message will remove any previous messages with the key value of 1. Since this function will be called each frame, each message will be removed when it has been on the screen for the full 1.5 seconds. Compile and press Play and notice that we are given the value of DeltaTime for any given frame it is changing rapidly, as the value of DeltaTime varies each frame.

![](bbox=[0.15, 0.53, 0.85, 0.85])

Figure 10.8: Printing DeltaTime each frame