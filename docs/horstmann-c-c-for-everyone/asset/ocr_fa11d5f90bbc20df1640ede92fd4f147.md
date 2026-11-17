# Processing Text Files

![](bbox=[0.096, 0.112, 0.252, 0.226])

Processing text files that contain real data can be surprisingly challenging. This How To gives you step-by-step guidance.

As an example, we will consider this task: Read two country data files, worldpop.txt and worldarea.txt (supplied with the book's companion code). Both files contain the same countries in the same order. Write a file world_pop_density.txt that contains country names and population densities (people per square km), with the country names aligned left and the numbers aligned right:

+   - Afghanistan 50.56
+   - Akrotiri 127.64
+   - Albania 125.91
+   - Algeria 14.18
+   - American Samoa 288.92

![](bbox=[0.623, 0.162, 0.922, 0.362])

# Step 1 Understand the processing task.

As always, you need to have a clear understanding of the task before designing a solution. Can you carry out the task by hand (perhaps with smaller input files)? If not, get more information about the problem. The following pseudocode describes our processing task:

```
While there are more lines to be read
  Read a line from each file.
  Extract the country name.
  population <- number following the country name in the first line
  area = number following country name in the second line
  If area = 0
    density = population / area
  Print country name and density.
```

# Step 2 Determine which files you need to read and write.

This should be clear from the problem. In our example, there are two input files, the population data and the area data, and one output file.

# Step 3 Choose a method for obtaining the file names.

There are three options:

+   - Hard-coding the file names (such as "worldpop.txt")
+   - Asking the user:
+     cout << "Enter filename: ";
+     cin >> filename;
+     in_file.open(filename.c_str());
+   - Using command-line arguments for the file names

In our example, we use hard-coded file names for simplicity.

# Step 4 Choose between line, word, and character-based input.

As a rule of thumb, read lines if the input data is grouped by lines. That is the case with tabular data, as in our example, or when you need to report line numbers.