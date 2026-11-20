```
// when task begins,
// disable getPrimesButton and enable cancelButton
task.setOnRunning((succeededEvent) -> {
    getPrimesButton.setDisable(true);
    cancelButton.setDisable(false);
});

// when task completes successfully,
// enable getPrimesButton and disable cancelButton
task.setOnSucceeded((succeededEvent) -> {
    getPrimesButton.setDisable(false);
    cancelButton.setDisable(true);
});

// create ExecutorService to manage threads
ExecutorService executorService =
    Executors.newFixedThreadPool(1);
executorService.execute(task); // start the task
executorService.shutdown();
}
catch (NumberFormatException e) {
    inputTextField.setText("Enter an integer");
    inputTextField.selectAll();
    inputTextField.requestFocus();
}
}

// cancel task when user presses Cancel Button
@FXML
void cancelButtonPressed(ActionEvent event) {
    if (task != null) {
        task.cancel(); // terminate the task
        getPrimesButton.setDisable(false);
        cancelButton.setDisable(true);
    }
}
}
```

![](bbox=[0.18, 0.68, 0.46, 0.9])

![](bbox=[0.52, 0.68, 0.8, 0.9])

Fig. 23.28 | Displaying prime numbers as they're calculated and updating a ProgressBar. (Part 3 of 4).