# Step 4: Fit and train your model

We chose the number of epochs that would enable us to move toward a binary accuracy of 1.0 most of the time. Here we load the NumPy arrays with the input (X) and our expected output (y). The validation_data parameter compares the outputs of the trained network in each epoch and then generates val_acc and val_loss and stores them in the history variable:

```
history = model.fit(X, y, epochs=2000,
                    validation_data = (X, y))
```

Then we print a summary of the model so that we can make sure it was constructed in the way we expected:

```
model.summary()
```

Next, we print the values from the history variable, which we will then graph:

```
# printing out to file
loss_history = history.history["loss"]
numpy_loss_history = np.array(loss_history)
np.savetxt("loss_history.txt", numpy_loss_history,
           delimiter="\n")

binary_accuracy_history = history.history["binary_accuracy"]
numpy_binary_accuracy = np.array(binary_accuracy_history)
np.savetxt("binary_accuracy.txt", numpy_binary_accuracy, delimiter="\n")
```

# Step 5: Evaluate the model

We run the model to predict the outputs from all the inputs of X, using the round function to make the outputs either 0 or 1. Note that the round function replaces the criteria we used in our pure Python model, which was <0.1 = "0" and >0.9 = "1". We also calculate the average of all the binary_accuracy values of all epochs, but the number isn't useful — except to show us that the closer to 1.0, the fewer epochs it took to have the model succeed:

```
print(np.mean(history.history["binary_accuracy"]))

result = model.predict(X).round()

print(result)
```

Now it's time to move along to some results.