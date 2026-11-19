```
ui->responseString->setFocus();
ui->nextButton->setEnabled(true);
}
{ . . . . }
```

Figure 9.26 is a screenshot of the running program after the exposure time and string length have been selected.

![](bbox=[0.17, 0.3, 0.83, 0.59])

FIGURE 9.26 Speed Reader Screenshot

# 9.9.1.1 Exercises: QTimer

+   1. Modify the speed-reader application (beginning with Example 9.17) so that the amount of time for typing in the response string is limited to an amount specified by the user. You need to add another input widget to the user interface.

+   2. Give the user the option of working with words in some language instead of random strings of characters. For this problem, feel free to use the file src/handouts/canadian-english-small, which contains words from a peculiar dialect of English. You can download the src tarball from our [dist] directory. How can you control the string length for these words?